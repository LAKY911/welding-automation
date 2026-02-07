# WELDING AUTOMATION DEVELOPMENT SKILL
## For Claude Code - Robot-Agnostic Welding System

**Skill Version**: 1.0  
**Target Project**: Robot-Agnostic Welding Automation with KUKA iiwa 14  
**Framework**: ROS2 Jazzy + NVIDIA Isaac Sim + lbr-stack  

---

## Skill Purpose

This skill guides Claude Code in developing a production-grade, robot-agnostic welding automation system. The skill encompasses vision processing, path planning, kinematics, robot control, and deployment strategies.

---

## Project Context

### System Architecture

```
Application Layer (Robot-Agnostic)
  ├── Vision: 3D scanning, seam detection
  ├── Planning: Path generation, optimization
  └── Execution: Welding coordination, monitoring
       ↓
Abstraction Layer
  ├── MoveIt2: Motion planning
  └── ros2_control: Joint control
       ↓
Hardware Layer (Robot-Specific)
  └── lbr-stack (KUKA) / ur_robot_driver (UR) / etc.
```

### Key Technologies

- **ROS2**: Jazzy Jalisco (Ubuntu 24.04)
- **Simulation**: NVIDIA Isaac Sim 2024.x
- **Vision**: Intel RealSense D455
- **Robot**: KUKA LBR iiwa 14 R820 (primary), extensible to others
- **Languages**: Python 3.11, C++ (for performance-critical code)

---

## Development Workflow

### Phase 1: Setup & Foundation (Weeks 1-4)

**Tasks**:
1. Initialize ROS2 workspace
2. Set up Isaac Sim environment
3. Install lbr-stack
4. Create basic robot model
5. Implement forward kinematics

**Code Quality Standards**:
```python
# All Python code must:
# - Follow PEP 8 (enforced by black)
# - Include type hints
# - Have docstrings (Google style)
# - Be tested (pytest)
# - Pass mypy type checking

from typing import List, Optional
import numpy as np
from geometry_msgs.msg import Pose

def calculate_tcp_pose(
    joint_angles: List[float],
    dh_parameters: np.ndarray
) -> Pose:
    """
    Calculate TCP pose using forward kinematics.
    
    Args:
        joint_angles: List of 7 joint angles in radians
        dh_parameters: 7x4 array of DH parameters
    
    Returns:
        TCP pose in robot base frame
        
    Raises:
        ValueError: If joint_angles length != 7
        
    Example:
        >>> q = [0, 0, 0, 0, 0, 0, 0]
        >>> dh = get_iiwa14_dh_parameters()
        >>> pose = calculate_tcp_pose(q, dh)
    """
    if len(joint_angles) != 7:
        raise ValueError(f"Expected 7 joints, got {len(joint_angles)}")
    
    # Implementation...
    pass
```

**File Organization**:
```
src/welding_planning/
├── welding_planning/
│   ├── __init__.py
│   ├── path_generator.py      # Main path planning logic
│   ├── kinematics.py          # FK/IK solvers
│   └── utils/
│       ├── __init__.py
│       ├── transforms.py      # Transform utilities
│       └── math_utils.py      # Math helpers
├── test/
│   ├── test_path_generator.py
│   └── test_kinematics.py
├── launch/
│   └── planning.launch.py
├── config/
│   └── planning_params.yaml
├── package.xml
├── setup.py
└── README.md
```

---

## Best Practices for Each Component

### 1. Vision Processing (welding_vision)

**Edge Detection Algorithm**:
```python
class SeamDetector:
    """
    Detect weld seams from 3D mesh using dihedral angle method.
    
    This is ROBOT-AGNOSTIC - works with any camera system.
    """
    
    def __init__(self, angle_threshold: float = 30.0):
        """
        Initialize seam detector.
        
        Args:
            angle_threshold: Minimum angle (degrees) to consider sharp edge
        """
        self.angle_threshold = np.deg2rad(angle_threshold)
    
    def detect_seams(
        self, 
        mesh: trimesh.Trimesh
    ) -> List[np.ndarray]:
        """
        Detect weld seams as continuous paths of sharp edges.
        
        Algorithm:
        1. Find edges where adjacent faces meet at sharp angle
        2. Build graph from edge segments
        3. Extract continuous paths via graph traversal
        
        Args:
            mesh: Input triangular mesh
            
        Returns:
            List of seam paths, each as Nx3 array of 3D points
            
        Performance:
            O(E + V) where E = edges, V = vertices
        """
        # Get face adjacency information
        edges = mesh.edges_unique
        angles = mesh.face_adjacency_angles
        
        # Filter sharp edges
        sharp_mask = angles > self.angle_threshold
        sharp_edges = edges[sharp_mask]
        
        # Build graph and extract paths
        paths = self._extract_continuous_paths(
            sharp_edges, 
            mesh.vertices
        )
        
        return paths
```

**Key Points**:
- Use Open3D for point cloud processing
- Always filter outliers before meshing
- Implement voxel downsampling for performance
- Cache processed meshes to avoid recomputation

### 2. Path Planning (welding_planning)

**Robot-Agnostic Path Generation**:
```python
class WeldPathPlanner:
    """
    Generate weld trajectories for ANY robot.
    
    Uses MoveIt2 for IK solving, making it robot-independent.
    """
    
    def __init__(self, move_group_name: str = "manipulator"):
        """
        Initialize path planner.
        
        Args:
            move_group_name: MoveIt2 planning group name
                            (e.g., "arm" for KUKA, "manipulator" for UR)
        """
        self.move_group = MoveGroupInterface(move_group_name)
        self.torch_calculator = TorchOrientationCalculator()
    
    def generate_trajectory(
        self,
        seam: WeldSeam,
        weld_params: ProcessParameters
    ) -> JointTrajectory:
        """
        Convert weld seam to executable joint trajectory.
        
        ROBOT-AGNOSTIC: Works with any robot supported by MoveIt2.
        Simply load different URDF and MoveIt config.
        
        Args:
            seam: Detected weld seam with waypoints
            weld_params: Welding process parameters
            
        Returns:
            Joint trajectory for execution
            
        Workflow:
        1. Transform seam to robot base frame
        2. Compute TCP poses (torch orientation)
        3. Solve IK using MoveIt2 (robot-agnostic)
        4. Add velocity/acceleration profiles
        """
        # 1. Transform to base frame
        waypoints_base = self._transform_seam_to_base(seam)
        
        # 2. Compute TCP poses
        tcp_poses = []
        for wp in waypoints_base:
            pose = self.torch_calculator.calculate_pose(
                waypoint=wp.position,
                normal=wp.normal,
                tangent=wp.tangent,
                joint_type=seam.joint_type,
                weld_params=weld_params
            )
            tcp_poses.append(pose)
        
        # 3. IK solving (uses MoveIt2 - ROBOT AGNOSTIC)
        cartesian_plan = self.move_group.compute_cartesian_path(
            waypoints=tcp_poses,
            eef_step=0.002,  # 2mm Cartesian step
            jump_threshold=0.0,
            avoid_collisions=True
        )
        
        # 4. Time parameterization
        trajectory = self._add_time_params(
            cartesian_plan,
            max_velocity=weld_params.travel_speed,
            max_acceleration=0.5  # Conservative for welding
        )
        
        return trajectory
```

**Key Points**:
- Always operate in Cartesian space first
- Use MoveIt2 for IK (robot-agnostic)
- Validate joint limits before execution
- Implement approach/retract motions

### 3. Torch Orientation Calculation

**Welding Angles**:
```python
class TorchOrientationCalculator:
    """
    Calculate 6-DOF torch pose for welding.
    
    Implements standard welding terminology:
    - Travel angle: Along weld direction
    - Work angle: Perpendicular to weld
    - Angle of attack: Torch tilt
    """
    
    def calculate_pose(
        self,
        waypoint: np.ndarray,
        normal: np.ndarray,
        tangent: np.ndarray,
        joint_type: str,
        weld_params: ProcessParameters
    ) -> np.ndarray:
        """
        Calculate 6-DOF torch pose.
        
        Args:
            waypoint: 3D position on weld seam
            normal: Surface normal (perpendicular to workpiece)
            tangent: Weld direction (along seam)
            joint_type: BUTT, FILLET, LAP, etc.
            weld_params: Process parameters
            
        Returns:
            4x4 homogeneous transformation matrix
            
        Coordinate Frames:
        - Z-axis: Perpendicular to surface (normal direction)
        - X-axis: Along weld direction (tangent)
        - Y-axis: Cross product (lateral)
        
        Welding Angles Applied:
        1. Travel angle (rotation around Y)
        2. Work angle (rotation around X) - depends on joint type
        3. Angle of attack (fine adjustment)
        """
        from scipy.spatial.transform import Rotation
        
        # Normalize vectors
        z_base = normal / np.linalg.norm(normal)
        x_base = tangent / np.linalg.norm(tangent)
        y_base = np.cross(z_base, x_base)
        y_base /= np.linalg.norm(y_base)
        
        # Ensure orthogonality
        x_base = np.cross(y_base, z_base)
        
        # Build base rotation matrix
        R_base = np.column_stack([x_base, y_base, z_base])
        
        # Apply welding angles
        if joint_type == "FILLET":
            work_angle = 45  # Bisect the corner
        elif joint_type == "BUTT":
            work_angle = 0   # Perpendicular
        else:
            work_angle = weld_params.work_angle
        
        # Rotation sequence
        R_travel = Rotation.from_euler(
            'y', weld_params.travel_angle, degrees=True
        ).as_matrix()
        
        R_work = Rotation.from_euler(
            'x', work_angle, degrees=True
        ).as_matrix()
        
        R_attack = Rotation.from_euler(
            'y', -weld_params.angle_of_attack, degrees=True
        ).as_matrix()
        
        # Combined rotation
        R_final = R_base @ R_attack @ R_work @ R_travel
        
        # TCP position (offset by standoff distance)
        tcp_position = waypoint + z_base * weld_params.standoff_distance
        
        # Build 4x4 matrix
        pose = np.eye(4)
        pose[:3, :3] = R_final
        pose[:3, 3] = tcp_position
        
        return pose
```

### 4. Inverse Kinematics (for 7-DOF KUKA iiwa)

**Redundancy Resolution**:
```python
class IIWA_IK_Solver:
    """
    IK solver with null-space optimization for 7-DOF KUKA iiwa.
    
    Handles redundancy by optimizing secondary objectives.
    """
    
    def solve_ik(
        self,
        target_pose: np.ndarray,
        q_current: np.ndarray,
        secondary_objective: str = "manipulability"
    ) -> Optional[np.ndarray]:
        """
        Solve IK with null-space optimization.
        
        Args:
            target_pose: 4x4 target TCP pose
            q_current: Current joint configuration (7,)
            secondary_objective: 
                - 'manipulability': Maximize manipulability
                - 'joint_center': Stay near joint limit centers
                - 'avoid_limits': Avoid joint limits
                
        Returns:
            Joint angles (7,) or None if no solution
            
        Algorithm:
        1. Primary task: Reach target pose (Jacobian pseudoinverse)
        2. Secondary task: Optimize in null space
        
        Math:
            q = q_current + J† (x_target - x_current) + (I - J†J) grad(h)
            where h is secondary objective function
        """
        # Primary task: Numerical IK
        q_primary = self._solve_numerical_ik(
            target_pose, 
            q_current,
            max_iter=100,
            tol=1e-4
        )
        
        if q_primary is None:
            return None
        
        # Secondary task: Null-space optimization
        J = self.fk_solver.jacobian(q_primary)
        J_pinv = np.linalg.pinv(J)
        
        # Null-space projector
        N = np.eye(7) - J_pinv @ J
        
        # Gradient of secondary objective
        if secondary_objective == "manipulability":
            grad = self._manipulability_gradient(q_primary)
        elif secondary_objective == "joint_center":
            q_center = (self.q_min + self.q_max) / 2
            grad = -(q_primary - q_center)
        elif secondary_objective == "avoid_limits":
            grad = self._joint_limit_gradient(q_primary)
        else:
            grad = np.zeros(7)
        
        # Project into null space
        grad_null = N @ grad
        
        # Update (small gain for stability)
        q_optimized = q_primary + 0.1 * grad_null
        
        # Clip to limits
        q_optimized = np.clip(q_optimized, self.q_min, self.q_max)
        
        return q_optimized
```

---

## Integration with lbr-stack

### Launch File Configuration

```python
# launch/iiwa14_welding.launch.py

from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription
from launch.substitutions import PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare

def generate_launch_description():
    """
    Launch KUKA iiwa 14 with welding system.
    
    Components:
    1. lbr-stack hardware interface (FRI communication)
    2. MoveIt2 motion planning
    3. RealSense camera
    4. Welding application nodes
    """
    
    # 1. LBR-Stack Hardware Interface
    lbr_hardware = IncludeLaunchDescription(
        PathJoinSubstitution([
            FindPackageShare('lbr_bringup'),
            'launch',
            'hardware.launch.py'
        ]),
        launch_arguments={
            'model': 'iiwa14',
            'fri_client_version': '1.15',
            'robot_name': 'iiwa',
            'use_fake_hardware': 'false',
            'robot_ip': '192.168.0.5',
            'client_port': '30200',
        }.items()
    )
    
    # 2. MoveIt2 Configuration
    moveit2 = IncludeLaunchDescription(
        PathJoinSubstitution([
            FindPackageShare('lbr_moveit_config'),
            'launch',
            'move_group.launch.py'
        ]),
        launch_arguments={
            'robot_name': 'iiwa',
        }.items()
    )
    
    # 3. RealSense Camera
    camera = IncludeLaunchDescription(
        PathJoinSubstitution([
            FindPackageShare('realsense2_camera'),
            'launch',
            'rs_launch.py'
        ]),
        launch_arguments={
            'align_depth.enable': 'true',
            'enable_rgbd': 'true',
            'enable_sync': 'true',
        }.items()
    )
    
    # 4. Welding Application Nodes
    from launch_ros.actions import Node
    
    vision_node = Node(
        package='welding_vision',
        executable='pointcloud_processor',
        name='pointcloud_processor',
        parameters=[
            PathJoinSubstitution([
                FindPackageShare('welding_vision'),
                'config',
                'vision_params.yaml'
            ])
        ]
    )
    
    planning_node = Node(
        package='welding_planning',
        executable='path_generator',
        name='path_generator'
    )
    
    execution_node = Node(
        package='welding_execution',
        executable='welding_coordinator',
        name='welding_coordinator'
    )
    
    return LaunchDescription([
        lbr_hardware,
        moveit2,
        camera,
        vision_node,
        planning_node,
        execution_node,
    ])
```

---

## Testing Strategy

### Unit Tests

```python
# test/test_torch_orientation.py

import pytest
import numpy as np
from welding_planning.torch_orientation import TorchOrientationCalculator
from welding_interfaces.msg import ProcessParameters

class TestTorchOrientation:
    """Test torch orientation calculations."""
    
    @pytest.fixture
    def calculator(self):
        """Create calculator instance."""
        return TorchOrientationCalculator()
    
    @pytest.fixture
    def weld_params(self):
        """Default welding parameters."""
        params = ProcessParameters()
        params.angle_of_attack = 10.0  # degrees
        params.travel_angle = 5.0
        params.work_angle = 0.0
        params.standoff_distance = 0.012  # 12mm
        return params
    
    def test_butt_joint_orientation(self, calculator, weld_params):
        """Test torch pose for butt joint."""
        waypoint = np.array([0.5, 0, 0.3])
        normal = np.array([0, 0, 1])  # Pointing up
        tangent = np.array([1, 0, 0])  # Along X-axis
        
        pose = calculator.calculate_pose(
            waypoint, normal, tangent, "BUTT", weld_params
        )
        
        # Verify it's 4x4 matrix
        assert pose.shape == (4, 4)
        
        # Verify position offset by standoff
        expected_position = waypoint + normal * weld_params.standoff_distance
        np.testing.assert_array_almost_equal(
            pose[:3, 3], 
            expected_position,
            decimal=6
        )
        
        # Verify rotation matrix properties
        R = pose[:3, :3]
        np.testing.assert_almost_equal(
            np.linalg.det(R), 
            1.0,
            decimal=6,
            err_msg="Rotation matrix determinant should be 1"
        )
    
    def test_fillet_joint_orientation(self, calculator, weld_params):
        """Test torch pose for fillet joint (45° work angle)."""
        waypoint = np.array([0.5, 0, 0.3])
        normal = np.array([0, 0, 1])
        tangent = np.array([1, 0, 0])
        
        pose = calculator.calculate_pose(
            waypoint, normal, tangent, "FILLET", weld_params
        )
        
        # For fillet, work angle should be 45°
        # Verify torch is tilted
        assert pose[2, 2] < 1.0  # Z-component changed
    
    @pytest.mark.parametrize("joint_type", ["BUTT", "FILLET", "LAP", "CORNER"])
    def test_all_joint_types(self, calculator, weld_params, joint_type):
        """Test all supported joint types."""
        waypoint = np.array([0.5, 0, 0.3])
        normal = np.array([0, 0, 1])
        tangent = np.array([1, 0, 0])
        
        pose = calculator.calculate_pose(
            waypoint, normal, tangent, joint_type, weld_params
        )
        
        assert pose is not None
        assert pose.shape == (4, 4)
```

### Integration Tests

```python
# test/test_vision_planning_integration.py

import pytest
import rclpy
from welding_interfaces.srv import DetectSeams, GenerateWeldPath

class TestVisionPlanningIntegration:
    """Test integration between vision and planning."""
    
    @pytest.fixture(scope="class")
    def ros_context(self):
        """Initialize ROS2 context."""
        rclpy.init()
        yield
        rclpy.shutdown()
    
    def test_seam_to_trajectory_pipeline(self, ros_context):
        """
        Test complete pipeline:
        1. Scan workpiece
        2. Detect seams
        3. Generate trajectory
        """
        node = rclpy.create_node('test_integration')
        
        # Call seam detection service
        detect_client = node.create_client(
            DetectSeams, 
            '/detect_seams'
        )
        detect_client.wait_for_service(timeout_sec=5.0)
        
        detect_request = DetectSeams.Request()
        detect_request.mesh_topic = '/scan/mesh'
        
        future = detect_client.call_async(detect_request)
        rclpy.spin_until_future_complete(node, future)
        
        seams = future.result().seams
        assert len(seams) > 0, "Should detect at least one seam"
        
        # Call path generation service
        path_client = node.create_client(
            GenerateWeldPath,
            '/generate_weld_path'
        )
        path_client.wait_for_service(timeout_sec=5.0)
        
        path_request = GenerateWeldPath.Request()
        path_request.seam = seams[0]
        
        future = path_client.call_async(path_request)
        rclpy.spin_until_future_complete(node, future)
        
        trajectory = future.result().trajectory
        assert trajectory.points is not None
        assert len(trajectory.points) > 0
        
        node.destroy_node()
```

---

## Common Pitfalls & Solutions

### 1. Coordinate Frame Confusion

**Problem**: Mixing up camera frame, robot base frame, and TCP frame.

**Solution**: Always be explicit about frames.
```python
# BAD - ambiguous
waypoint = detect_seam()

# GOOD - explicit frame
waypoint_camera = detect_seam()  # In camera frame
waypoint_base = transform_to_base(waypoint_camera, tf_buffer)
```

### 2. Joint Limit Violations

**Problem**: IK solver returns joints outside limits.

**Solution**: Always validate.
```python
def is_valid_configuration(q: np.ndarray) -> bool:
    """Check if joint configuration is within limits."""
    return np.all(q >= Q_MIN) and np.all(q <= Q_MAX)

q_solution = ik_solver.solve(target_pose)
if q_solution is not None and is_valid_configuration(q_solution):
    execute_trajectory(q_solution)
else:
    logger.error("IK solution violates joint limits")
```

### 3. Race Conditions in ROS2

**Problem**: Callback processing message before initialization complete.

**Solution**: Use lifecycle nodes or explicit ready flags.
```python
class PathGenerator(Node):
    def __init__(self):
        super().__init__('path_generator')
        self._ready = False
        
        # Initialize everything first
        self.move_group = MoveGroupInterface("manipulator")
        
        # Then create subscription
        self.subscription = self.create_subscription(
            WeldSeam,
            '/detected_seams',
            self.seam_callback,
            10
        )
        
        self._ready = True
    
    def seam_callback(self, msg):
        if not self._ready:
            self.get_logger().warn("Not ready yet, skipping")
            return
        
        # Process...
```

### 4. Memory Leaks with Point Clouds

**Problem**: Large point clouds accumulate in memory.

**Solution**: Explicit cleanup and downsampling.
```python
def process_pointcloud(self, pcd_msg):
    # Convert to Open3D
    pcd = msg_to_open3d(pcd_msg)
    
    try:
        # Downsample immediately
        pcd = pcd.voxel_down_sample(voxel_size=0.002)
        
        # Process...
        result = self.detect_seams(pcd)
        
    finally:
        # Explicit cleanup
        del pcd
        gc.collect()
    
    return result
```

---

## Performance Optimization

### 1. Use NumPy Vectorization

```python
# BAD - Python loop
angles = []
for i in range(len(vectors)):
    angle = np.arccos(np.dot(vectors[i], reference))
    angles.append(angle)

# GOOD - Vectorized
angles = np.arccos(vectors @ reference)
```

### 2. Cache Expensive Computations

```python
from functools import lru_cache

class IIWAKinematics:
    
    @lru_cache(maxsize=1000)
    def forward_kinematics(self, q_tuple: tuple) -> np.ndarray:
        """FK with caching (tuple for hashability)."""
        q = np.array(q_tuple)
        # Compute FK...
        return T
```

### 3. Parallel Processing

```python
from concurrent.futures import ThreadPoolExecutor

def process_multiple_seams(seams: List[WeldSeam]) -> List[Trajectory]:
    """Process seams in parallel."""
    with ThreadPoolExecutor(max_workers=4) as executor:
        trajectories = list(executor.map(
            self.generate_trajectory,
            seams
        ))
    return trajectories
```

---

## Deployment Checklist

- [ ] All unit tests pass (`colcon test`)
- [ ] Integration tests pass
- [ ] Code formatted (black, clang-format)
- [ ] Type hints complete (mypy passes)
- [ ] Documentation updated
- [ ] CHANGELOG.md updated
- [ ] Version bumped
- [ ] Docker image builds
- [ ] Tested in Isaac Sim
- [ ] Tested with lbr-stack mock
- [ ] Tested on real hardware
- [ ] Safety features verified
- [ ] Performance benchmarks meet targets

---

## Quick Reference Commands

```bash
# Build workspace
colcon build --symlink-install --packages-select welding_vision welding_planning

# Run tests
colcon test --packages-select welding_vision
colcon test-result --verbose

# Format code
black src/
clang-format -i src/**/*.cpp

# Type check
mypy src/welding_vision/welding_vision/

# Launch simulation
ros2 launch welding_bringup isaac_sim.launch.py robot:=iiwa14

# Launch real hardware
ros2 launch welding_bringup hardware.launch.py robot:=iiwa14

# Monitor topics
ros2 topic list
ros2 topic echo /weld/detected_seams

# Check transforms
ros2 run tf2_ros tf2_echo base_link camera_link
```

---

## Conclusion

This skill provides comprehensive guidance for developing a robot-agnostic welding automation system. Key principles:

1. **Robot Independence**: Core logic uses standard ROS2 interfaces
2. **Quality First**: Type hints, tests, documentation
3. **Simulation-Driven**: Test in Isaac Sim before real hardware
4. **Modularity**: Clear separation of vision, planning, execution
5. **Performance**: Optimize critical paths, cache when possible

Follow this skill to produce production-grade, maintainable code that works across multiple robot platforms.

