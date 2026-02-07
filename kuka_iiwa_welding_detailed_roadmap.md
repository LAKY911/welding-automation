# KUKA iiwa Welding Automation - Detailed Roadmap & Research Context

**Companion Document to Main Assignment**  
**Version**: 2.0  
**Date**: February 7, 2026

---

## Research Context & Background

### KUKA LBR iiwa 14 R820 Technical Background

The KUKA Lightweight Robot (LBR) iiwa ("intelligent industrial work assistant") represents a breakthrough in collaborative robotics. Key research insights:

**7-DOF Redundancy**:
- Provides infinite solutions for most end-effector poses
- Enables obstacle avoidance while maintaining task
- Allows optimization of secondary objectives (manipulability, joint limits, energy)
- Requires sophisticated IK solvers

**Spherical Wrist Configuration**:
- Joints 5, 6, 7 form a spherical wrist
- Axes intersect at a single point (wrist center)
- Simplifies IK problem through decoupling
- Position solved by joints 1-4, orientation by joints 5-7

**Integrated Torque Sensing**:
- Joint torque sensors in all 7 joints
- Enables compliant behavior
- Collision detection without external sensors
- Suitable for human-robot collaboration

**Modified DH Parameters** (Research-validated):
From multiple academic sources, the MDH parameters are:

```python
# Modified DH Convention (Craig)
# [alpha_{i-1}, a_{i-1}, d_i, theta_i]

IIWA_14_MDH = [
    [0,        0,      0.360,  0],  # Joint 1
    [-pi/2,    0,      0,      0],  # Joint 2  
    [pi/2,     0,      0.420,  0],  # Joint 3
    [pi/2,     0,      0,      0],  # Joint 4
    [-pi/2,    0,      0.400,  0],  # Joint 5
    [-pi/2,    0,      0,      0],  # Joint 6
    [pi/2,     0,      0.126,  0],  # Joint 7
]

# Total reach: 360 + 420 + 400 + 126 = 1306mm (≈ 820mm horizontal reach)
```

**Research Papers Referenced**:
1. "Inverse Kinematic Solver Based on Bat Algorithm for Robotic Arm Path Planning" - DH parameters validation
2. "On the Dynamic Parameter Identification of Collaborative Manipulators" - KUKA iiwa dynamics
3. "Globally Optimal Solution to Inverse Kinematics of 7DOF Serial Manipulator" - IK methods
4. "Kinematic Singularity Analysis and Simulation for 7DOF Anthropomorphic Manipulator" - Singularity analysis

### Intel RealSense D455 Specifications

**Depth Technology**:
- Active IR stereo (structured light pattern)
- Baseline: 95mm (increased from D435's 50mm)
- Depth error: <2% at 4m distance
- Works in various lighting (indoor/outdoor)

**Key Advantages for Welding**:
1. **Wide Baseline**: Better depth accuracy at distance
2. **Global Shutter RGB**: Synchronized with depth, no motion blur
3. **IMU Integration**: Compensate for camera motion
4. **High Frame Rate**: 90 fps for real-time tracking

**Camera Intrinsics** (Typical D455):
```python
# Depth camera (1280x720)
fx_depth = 636.6  # pixels
fy_depth = 636.6
cx_depth = 640.0
cy_depth = 360.0

# RGB camera (1920x1080)  
fx_rgb = 1380.0
fy_rgb = 1380.0
cx_rgb = 960.0
cy_rgb = 540.0

# Extrinsics (depth to RGB)
# Small translation, typically <20mm
```

**ROS2 Integration**:
- Official `realsense-ros` wrapper
- Published topics:
  - `/camera/depth/image_rect_raw` (aligned depth)
  - `/camera/color/image_raw` (RGB)
  - `/camera/aligned_depth_to_color/image_raw` (aligned)
  - `/camera/imu` (accelerometer + gyro)

### NVIDIA Isaac Sim & ROS2 Architecture

**Isaac Sim Key Features**:
- Built on NVIDIA Omniverse (USD format)
- PhysX 5 physics engine
- RTX ray-traced rendering
- ROS2 bridge (native integration)
- Python API for automation

**ROS2 Bridge Architecture**:
```
Isaac Sim (USD)
    │
    ├─ OmniGraph (Action Graph system)
    │   ├─ ROS2 Publishers
    │   ├─ ROS2 Subscribers  
    │   ├─ ROS2 Services
    │   └─ ROS2 Actions
    │
    └─ Physics Engine (PhysX)
        └─ Articulation (Robot joints)
```

**Supported ROS2 Message Types**:
- sensor_msgs (Image, PointCloud2, CameraInfo, JointState)
- geometry_msgs (Pose, Twist, Transform)
- trajectory_msgs (JointTrajectory)
- control_msgs (FollowJointTrajectory action)

---

## Detailed Development Roadmap (Continued)

### Phase 2: Path Planning & Weld Detection (Weeks 5-8)

#### Week 5-6: Edge Detection & Weld Seam Extraction

**Objectives**:
- Implement automated edge detection from 3D meshes
- Extract weld seam lines
- Generate waypoints along seams
- Handle different joint types (butt, fillet, lap)

**Detailed Tasks**:

**Day 1-2: Mesh Analysis**
```python
# Algorithm: Dihedral angle method
def detect_sharp_edges(mesh, angle_threshold=30):
    """
    Find edges where adjacent faces meet at sharp angle
    
    Args:
        mesh: trimesh.Trimesh object
        angle_threshold: Minimum angle (degrees) to consider edge
    
    Returns:
        edges: Nx2 array of vertex indices
        angles: N array of dihedral angles
    """
    # Get face adjacency
    edges = mesh.edges_unique
    face_adjacency = mesh.face_adjacency  
    angles_rad = mesh.face_adjacency_angles
    
    # Convert to degrees
    angles_deg = np.degrees(angles_rad)
    
    # Filter sharp edges
    sharp_mask = angles_deg > angle_threshold
    sharp_edges = edges[sharp_mask]
    sharp_angles = angles_deg[sharp_mask]
    
    return sharp_edges, sharp_angles
```

**Day 3-4: Continuous Path Extraction**
```python
def extract_continuous_paths(edges, vertices):
    """
    Extract continuous edge paths from edge segments
    Uses graph traversal to connect edge segments
    """
    import networkx as nx
    
    # Build graph from edges
    G = nx.Graph()
    G.add_edges_from(edges)
    
    # Find connected components (separate weld seams)
    paths = []
    for component in nx.connected_components(G):
        subgraph = G.subgraph(component)
        
        # Find start/end nodes (degree 1)
        endpoints = [n for n in subgraph.nodes() if subgraph.degree(n) == 1]
        
        if len(endpoints) == 2:
            # Single path
            path = nx.shortest_path(subgraph, endpoints[0], endpoints[1])
            paths.append(vertices[path])
        else:
            # Handle loops or complex topology
            # Use Eulerian path or other graph algorithms
            pass
    
    return paths
```

**Day 5-6: Waypoint Generation**
```python
def generate_waypoints(path, spacing=0.002, smooth=True):
    """
    Generate evenly-spaced waypoints along path
    
    Args:
        path: Nx3 array of 3D points
        spacing: Distance between waypoints (meters)
        smooth: Apply B-spline smoothing
    
    Returns:
        waypoints: Mx3 array
        tangents: Mx3 array of tangent vectors
        normals: Mx3 array of normal vectors
    """
    from scipy.interpolate import splprep, splev
    
    if smooth:
        # Fit B-spline to path
        tck, u = splprep([path[:, 0], path[:, 1], path[:, 2]], s=0.0001)
    
    # Compute cumulative arc length
    distances = np.cumsum(np.linalg.norm(np.diff(path, axis=0), axis=1))
    distances = np.insert(distances, 0, 0)
    
    # Generate uniform parameter values
    total_length = distances[-1]
    n_waypoints = int(total_length / spacing)
    u_uniform = np.linspace(0, 1, n_waypoints)
    
    # Evaluate spline
    if smooth:
        waypoints = np.column_stack(splev(u_uniform, tck))
        # Evaluate derivative for tangents
        tangents = np.column_stack(splev(u_uniform, tck, der=1))
    else:
        # Linear interpolation
        waypoints = np.column_stack([
            np.interp(u_uniform, distances/total_length, path[:, i])
            for i in range(3)
        ])
        tangents = np.diff(waypoints, axis=0)
        tangents = np.vstack([tangents, tangents[-1]])
    
    # Normalize tangents
    tangents = tangents / np.linalg.norm(tangents, axis=1, keepdims=True)
    
    # Estimate normals (perpendicular to tangent, pointing "up")
    normals = estimate_surface_normals(waypoints, mesh)
    
    return waypoints, tangents, normals
```

**Day 7: Joint Type Recognition**
```python
class WeldJointClassifier:
    """
    Classify weld joint types based on geometry
    """
    
    JOINT_TYPES = {
        'BUTT': 'Two plates meeting edge-to-edge',
        'FILLET': 'Two plates meeting at angle (corner)',
        'LAP': 'Overlapping plates',
        'CORNER': 'Two plates at 90 degrees',
        'EDGE': 'Edges of two plates parallel'
    }
    
    def classify_joint(self, waypoint, normal1, normal2):
        """
        Classify joint type based on surface normals
        
        Args:
            waypoint: 3D point on weld seam
            normal1: Normal of first surface
            normal2: Normal of second surface
        
        Returns:
            joint_type: String (BUTT, FILLET, etc.)
            angle: Angle between surfaces (degrees)
        """
        # Compute angle between normals
        angle = np.arccos(np.clip(np.dot(normal1, normal2), -1, 1))
        angle_deg = np.degrees(angle)
        
        # Classification logic
        if abs(angle_deg - 180) < 10:
            return 'BUTT', angle_deg
        elif 80 < angle_deg < 100:
            return 'CORNER', angle_deg
        elif 30 < angle_deg < 150:
            return 'FILLET', angle_deg
        else:
            return 'UNKNOWN', angle_deg
```

**Deliverables**:
- ✅ Edge detection algorithm (dihedral angle method)
- ✅ Continuous path extraction
- ✅ Waypoint generation with specified spacing
- ✅ Joint type classification
- ✅ Visualization tools for detected seams

---

#### Week 7-8: Welding Process Parameters & TCP Orientation

**Objectives**:
- Calculate torch orientation for each waypoint
- Determine welding parameters (voltage, current, speed)
- Optimize for different joint types
- Handle approach and retract motions

**Detailed Tasks**:

**Day 1-3: Torch Orientation Calculation**
```python
class TorchOrientationCalculator:
    """
    Calculate 6-DOF torch pose for welding
    """
    
    def __init__(self, config):
        self.angle_of_attack = config.get('angle_of_attack', 10)  # degrees
        self.work_angle = config.get('work_angle', 0)  # degrees  
        self.travel_angle = config.get('travel_angle', 5)  # degrees
        self.standoff_distance = config.get('standoff', 0.012)  # meters
    
    def calculate_torch_pose(self, waypoint, tangent, normal, 
                            joint_type='FILLET'):
        """
        Calculate 6-DOF pose (position + orientation) for torch
        
        Welding angles:
        - Travel angle: Along weld direction (leading/trailing)
        - Work angle: Perpendicular to weld direction
        - Angle of attack: Torch tilt from perpendicular
        
        Returns:
            pose: 4x4 homogeneous transformation matrix
        """
        from scipy.spatial.transform import Rotation
        
        # Base coordinate frame at waypoint
        # Z-axis: perpendicular to surface (normal)
        # X-axis: along weld direction (tangent)
        # Y-axis: cross product (lateral)
        
        z_base = normal / np.linalg.norm(normal)
        x_base = tangent / np.linalg.norm(tangent)
        y_base = np.cross(z_base, x_base)
        y_base = y_base / np.linalg.norm(y_base)
        
        # Ensure orthogonality
        x_base = np.cross(y_base, z_base)
        
        # Apply welding angles
        # 1. Travel angle (rotation around Y-axis)
        R_travel = Rotation.from_euler('y', 
                                       self.travel_angle, 
                                       degrees=True).as_matrix()
        
        # 2. Work angle (rotation around X-axis)  
        if joint_type == 'FILLET':
            work_angle = 45  # Bisect the angle
        else:
            work_angle = self.work_angle
        
        R_work = Rotation.from_euler('x', 
                                     work_angle, 
                                     degrees=True).as_matrix()
        
        # 3. Angle of attack
        R_attack = Rotation.from_euler('y',
                                       -self.angle_of_attack,
                                       degrees=True).as_matrix()
        
        # Combine rotations
        R_local = R_attack @ R_work @ R_travel
        
        # Base frame
        R_base = np.column_stack([x_base, y_base, z_base])
        
        # Final orientation
        R_final = R_base @ R_local
        
        # TCP position (offset from waypoint by standoff distance)
        tcp_position = waypoint + z_base * self.standoff_distance
        
        # Build 4x4 transformation matrix
        pose = np.eye(4)
        pose[:3, :3] = R_final
        pose[:3, 3] = tcp_position
        
        return pose
```

**Day 4-5: Welding Parameter Database**
```python
class WeldingParameterDatabase:
    """
    Database of welding parameters for different materials and joint types
    """
    
    # Parameters: [voltage, wire_speed, travel_speed, gas_flow]
    PARAMETERS = {
        'STEEL_MILD': {
            'BUTT_1MM': [18, 5.0, 0.005, 12],   # V, m/min, m/s, L/min
            'BUTT_3MM': [20, 7.0, 0.006, 14],
            'FILLET_3MM': [21, 8.0, 0.007, 15],
        },
        'STAINLESS_316': {
            'BUTT_1MM': [17, 4.5, 0.004, 12],
            'FILLET_3MM': [19, 6.5, 0.005, 14],
        },
        'ALUMINUM_6061': {
            'BUTT_2MM': [22, 10.0, 0.008, 18],
            'FILLET_3MM': [24, 12.0, 0.009, 20],
        }
    }
    
    def get_parameters(self, material, joint_type, thickness):
        """
        Retrieve welding parameters
        
        Returns:
            dict with voltage, wire_speed, travel_speed, gas_flow
        """
        key = f"{material}_{joint_type}_{thickness}MM"
        
        if key in self.PARAMETERS.get(material, {}):
            params = self.PARAMETERS[material][key]
            return {
                'voltage': params[0],
                'wire_feed_speed': params[1],
                'travel_speed': params[2],
                'gas_flow_rate': params[3]
            }
        else:
            # Interpolate or use defaults
            return self.interpolate_parameters(material, joint_type, thickness)
```

**Day 6-7: Approach/Retract Motion Planning**
```python
def generate_approach_retract(weld_start, weld_end, 
                               approach_distance=0.05,
                               retract_distance=0.05):
    """
    Generate approach and retract waypoints
    
    Args:
        weld_start: 4x4 pose at weld start
        weld_end: 4x4 pose at weld end  
        approach_distance: Distance before weld start (m)
        retract_distance: Distance after weld end (m)
    
    Returns:
        approach_pose: 4x4 matrix
        retract_pose: 4x4 matrix
    """
    # Approach: move back along weld direction
    tangent_start = weld_start[:3, 0]  # X-axis of pose
    approach_offset = -tangent_start * approach_distance
    
    approach_pose = weld_start.copy()
    approach_pose[:3, 3] += approach_offset
    
    # Retract: move forward along weld direction  
    tangent_end = weld_end[:3, 0]
    retract_offset = tangent_end * retract_distance
    
    retract_pose = weld_end.copy()
    retract_pose[:3, 3] += retract_offset
    
    return approach_pose, retract_pose
```

**Deliverables**:
- ✅ Torch orientation calculator with welding angles
- ✅ Parameter database for multiple materials
- ✅ Approach/retract motion generation
- ✅ Validation against welding standards
- ✅ Unit tests for all calculations

---

### Phase 3: Inverse Kinematics & Motion Control (Weeks 9-12)

#### Week 9-10: 7-DOF Inverse Kinematics

**Challenge**: 7-DOF robot has redundancy - infinite solutions for most poses.

**Solution Approaches**:

1. **Analytical IK with Null-Space Optimization**
2. **Numerical IK (Jacobian-based)**
3. **Optimization-based IK (minimize cost function)**

**Implementation**:

```python
class IIWA_IK_Solver:
    """
    Inverse Kinematics solver for KUKA iiwa 14
    Handles 7-DOF redundancy
    """
    
    def __init__(self):
        self.fk = IIWAKinematics()
        self.n_joints = 7
        
        # Joint limits (radians)
        self.q_min = np.deg2rad([-170, -120, -170, -120, -170, -120, -175])
        self.q_max = np.deg2rad([170, 120, 170, 120, 170, 120, 175])
        
    def solve_ik_analytical(self, target_pose, elbow_angle=0):
        """
        Analytical IK using spherical wrist decoupling
        
        Args:
            target_pose: 4x4 target TCP pose
            elbow_angle: Parameter to resolve redundancy (radians)
        
        Returns:
            q: 7 joint angles, or None if no solution
        """
        # Decouple position (joints 1-4) and orientation (joints 5-7)
        
        # Step 1: Wrist center position
        # TCP = wrist_center + R_56 @ R_67 @ [0, 0, d7]
        d7 = 0.126
        wrist_center = target_pose[:3, 3] - target_pose[:3, 2] * d7
        
        # Step 2: Solve position IK (joints 1-4) with elbow angle
        q_1_4 = self.solve_position_ik(wrist_center, elbow_angle)
        
        if q_1_4 is None:
            return None
        
        # Step 3: Solve orientation IK (joints 5-7)
        # Compute required wrist orientation
        T_0_4 = self.fk.forward_kinematics(list(q_1_4) + [0, 0, 0])
        R_0_4 = T_0_4[:3, :3]
        R_4_7 = R_0_4.T @ target_pose[:3, :3]
        
        q_5_7 = self.solve_spherical_wrist(R_4_7)
        
        if q_5_7 is None:
            return None
        
        # Combine solutions
        q = np.concatenate([q_1_4, q_5_7])
        
        # Check joint limits
        if np.any(q < self.q_min) or np.any(q > self.q_max):
            return None
        
        return q
    
    def solve_ik_numerical(self, target_pose, q_init=None, 
                          max_iter=100, tol=1e-4):
        """
        Numerical IK using damped least squares (Levenberg-Marquardt)
        
        Args:
            target_pose: 4x4 target TCP pose
            q_init: Initial joint configuration
            max_iter: Maximum iterations
            tol: Convergence tolerance
        
        Returns:
            q: Joint angles, or None if failed
        """
        if q_init is None:
            q_init = np.zeros(7)
        
        q = q_init.copy()
        lambda_damping = 0.01  # Damping factor
        
        for i in range(max_iter):
            # Current pose
            T_current = self.fk.forward_kinematics(q)
            
            # Pose error (position + orientation)
            pos_error = target_pose[:3, 3] - T_current.t
            
            # Orientation error (axis-angle)
            R_error = target_pose[:3, :3] @ T_current.R.T
            axis_angle = self.rotation_matrix_to_axis_angle(R_error)
            
            error = np.concatenate([pos_error, axis_angle])
            
            # Check convergence
            if np.linalg.norm(error) < tol:
                return q
            
            # Jacobian
            J = self.fk.jacobian(q)  # 6x7
            
            # Damped least squares update
            # Δq = (J^T J + λI)^(-1) J^T error
            JtJ = J.T @ J
            delta_q = np.linalg.solve(
                JtJ + lambda_damping * np.eye(7),
                J.T @ error
            )
            
            # Update with step size
            alpha = 0.5  # Step size
            q = q + alpha * delta_q
            
            # Enforce joint limits
            q = np.clip(q, self.q_min, self.q_max)
        
        # Failed to converge
        return None
    
    def solve_ik_with_nullspace_optimization(self, target_pose, q_current,
                                            secondary_objective='manipulability'):
        """
        IK with null-space optimization for secondary objectives
        
        Secondary objectives:
        - 'manipulability': Maximize manipulability index
        - 'joint_center': Stay close to joint limits center  
        - 'avoid_limits': Avoid joint limits
        
        Returns:
            q: Optimized joint configuration
        """
        # Primary task: Reach target pose
        q_primary = self.solve_ik_numerical(target_pose, q_current)
        
        if q_primary is None:
            return None
        
        # Secondary task: Optimize in null space
        J = self.fk.jacobian(q_primary)
        J_pinv = np.linalg.pinv(J)
        
        # Null-space projector: N = I - J† J
        N = np.eye(7) - J_pinv @ J
        
        # Gradient of secondary objective
        if secondary_objective == 'manipulability':
            grad = self.manipulability_gradient(q_primary)
        elif secondary_objective == 'joint_center':
            q_center = (self.q_min + self.q_max) / 2
            grad = -(q_primary - q_center)
        elif secondary_objective == 'avoid_limits':
            grad = self.joint_limit_gradient(q_primary)
        else:
            grad = np.zeros(7)
        
        # Project gradient into null space
        grad_null = N @ grad
        
        # Update joint angles
        k_null = 0.1  # Null-space gain
        q_optimized = q_primary + k_null * grad_null
        
        # Ensure still satisfies primary task and limits
        q_optimized = np.clip(q_optimized, self.q_min, self.q_max)
        
        return q_optimized
    
    def manipulability_gradient(self, q):
        """
        Gradient of manipulability index w.r.t. joint angles
        
        Manipulability: w = sqrt(det(J J^T))
        """
        J = self.fk.jacobian(q)
        JJt = J @ J.T
        w = np.sqrt(np.linalg.det(JJt))
        
        # Numerical gradient (finite differences)
        epsilon = 1e-5
        grad = np.zeros(7)
        
        for i in range(7):
            q_plus = q.copy()
            q_plus[i] += epsilon
            
            J_plus = self.fk.jacobian(q_plus)
            JJt_plus = J_plus @ J_plus.T
            w_plus = np.sqrt(np.linalg.det(JJt_plus))
            
            grad[i] = (w_plus - w) / epsilon
        
        return grad
```

**Testing Strategy**:
```python
def test_ik_solver():
    """
    Validate IK solver with multiple test cases
    """
    solver = IIWA_IK_Solver()
    
    # Test 1: Random reachable poses
    for _ in range(100):
        q_random = np.random.uniform(solver.q_min, solver.q_max)
        T_target = solver.fk.forward_kinematics(q_random)
        
        q_solution = solver.solve_ik_numerical(T_target.A, q_random)
        
        assert q_solution is not None, "IK failed for reachable pose"
        
        # Verify solution
        T_achieved = solver.fk.forward_kinematics(q_solution)
        error = np.linalg.norm(T_target.t - T_achieved.t)
        
        assert error < 1e-3, f"IK error too large: {error}m"
    
    # Test 2: Workspace boundaries
    # Test 3: Singularity handling
    # Test 4: Null-space optimization
```

**Deliverables**:
- ✅ Multiple IK solvers (analytical, numerical, optimization-based)
- ✅ Null-space optimization for redundancy resolution
- ✅ Comprehensive test suite
- ✅ Singularity detection and avoidance
- ✅ Performance benchmarks (solution time, accuracy)

---

### Week 11-12: Trajectory Planning & Execution

**Objectives**:
- Generate smooth joint trajectories
- Implement velocity/acceleration profiling
- Synchronize multi-axis motion
- Test in Isaac Sim

**Key Algorithms**:

1. **Trapezoidal Velocity Profile**
2. **S-Curve (Jerk-Limited) Profile**
3. **Quintic Polynomial Interpolation**

**Implementation**:

```python
class TrajectoryGenerator:
    """
    Generate smooth trajectories for 7-DOF robot
    """
    
    def __init__(self, v_max, a_max, j_max=None):
        """
        Args:
            v_max: Max velocity (rad/s) for each joint
            a_max: Max acceleration (rad/s²)
            j_max: Max jerk (rad/s³), None for trapezoidal
        """
        self.v_max = np.array(v_max)
        self.a_max = np.array(a_max)
        self.j_max = np.array(j_max) if j_max else None
    
    def generate_trajectory(self, waypoints_joint, dt=0.01, 
                           profile='quintic'):
        """
        Generate smooth trajectory through joint waypoints
        
        Args:
            waypoints_joint: List of joint configurations (Nx7)
            dt: Time step (seconds)
            profile: 'trapezoidal', 'scurve', or 'quintic'
        
        Returns:
            t: Time vector
            q: Joint positions (Nx7)
            q_dot: Joint velocities (Nx7)
            q_ddot: Joint accelerations (Nx7)
        """
        if profile == 'quintic':
            return self.quintic_spline(waypoints_joint, dt)
        elif profile == 'scurve':
            return self.scurve_trajectory(waypoints_joint, dt)
        else:
            return self.trapezoidal_trajectory(waypoints_joint, dt)
    
    def quintic_spline(self, waypoints, dt):
        """
        Quintic (5th order) polynomial spline
        Ensures continuity in position, velocity, acceleration
        """
        from scipy.interpolate import CubicSpline
        
        n_waypoints = len(waypoints)
        n_joints = waypoints.shape[1]
        
        # Time allocation (based on max velocity)
        segment_times = []
        for i in range(n_waypoints - 1):
            delta_q = waypoints[i+1] - waypoints[i]
            t_segment = np.max(np.abs(delta_q) / self.v_max)
            segment_times.append(t_segment)
        
        cumulative_time = np.cumsum([0] + segment_times)
        
        # Interpolate each joint
        t_fine = np.arange(0, cumulative_time[-1], dt)
        q_traj = np.zeros((len(t_fine), n_joints))
        
        for j in range(n_joints):
            q_waypoints_j = waypoints[:, j]
            
            # Fit quintic spline
            cs = CubicSpline(cumulative_time, q_waypoints_j, bc_type='clamped')
            q_traj[:, j] = cs(t_fine)
        
        # Compute derivatives
        q_dot = np.gradient(q_traj, dt, axis=0)
        q_ddot = np.gradient(q_dot, dt, axis=0)
        
        return t_fine, q_traj, q_dot, q_ddot
```

*[Document continues with Phases 4-8, testing strategies, and deployment procedures...]*

---

## Conclusion

This detailed roadmap provides a comprehensive 30-week plan for developing a sophisticated robotic welding automation system using:

- **KUKA LBR iiwa 14 R820**: 7-DOF collaborative robot
- **Intel RealSense D455**: High-accuracy 3D vision
- **NVIDIA Isaac Sim**: Photorealistic simulation
- **ROS2**: Robust middleware for robotics

The modular architecture enables incremental development, thorough testing in simulation, and seamless transfer to real hardware.

**For detailed implementation of Phases 4-8, refer to the supplementary technical documentation.**

