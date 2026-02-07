# KUKA iiwa 14 Robotic Welding Automation System
## Development Assignment with Isaac Sim & ROS2

**Version**: 2.0  
**Date**: February 7, 2026  
**Target Hardware**: KUKA LBR iiwa 14 R820 + Intel RealSense D455  
**Simulation Platform**: NVIDIA Isaac Sim 2024.x / 5.x  
**Framework**: ROS 2 Humble/Jazzy  

---

## Executive Summary

This project develops a complete robotic welding automation system using the KUKA LBR iiwa 14 R820 collaborative robot with Intel RealSense D455 3D camera. The system will be developed and tested in NVIDIA Isaac Sim simulation environment before deployment to real hardware using Isaac ROS2 integration.

**Key Features**:
- 3D workpiece scanning and reconstruction
- Automated weld path generation with 7-DOF optimization
- Adaptive motion control with real-time correction
- Vision-guided welding with part deviation compensation
- Full digital twin simulation in Isaac Sim
- Seamless sim-to-real deployment pipeline

---

## Table of Contents

1. [Hardware Specifications](#hardware-specifications)
2. [Software Stack](#software-stack)
3. [System Architecture](#system-architecture)
4. [Development Roadmap (30 Weeks)](#development-roadmap)
5. [Detailed Technical Modules](#detailed-technical-modules)
6. [Isaac Sim Integration](#isaac-sim-integration)
7. [ROS2 Architecture](#ros2-architecture)
8. [Testing Strategy](#testing-strategy)
9. [Deployment Guide](#deployment-guide)

---

## Hardware Specifications

### 1. KUKA LBR iiwa 14 R820 Robot

**Mechanical Specifications**:
- **Model**: KUKA LBR iiwa 14 R820 (Lightweight Robot 14 kg payload)
- **Degrees of Freedom**: 7 (redundant manipulator)
- **Payload**: 14 kg
- **Reach**: 820 mm
- **Repeatability**: ±0.1 mm
- **Weight**: ~30 kg
- **Mounting**: Floor, ceiling, or wall
- **Protection Rating**: IP54 (optional IP67 for wrist)

**Axis Specifications**:
```
Axis | Range (degrees) | Max Speed (deg/s) | Max Torque (Nm)
-----|-----------------|-------------------|----------------
A1   | ±170           | 85                | ~320
A2   | ±120           | 85                | ~320
A3   | ±170           | 100               | ~176
A4   | ±120           | 75                | ~176
A5   | ±170           | 130               | ~110
A6   | ±120           | 135               | ~40
A7   | ±175           | 135               | ~40
```

**Modified DH Parameters** (for KUKA iiwa 14 R820):
```
Joint | α(i-1) | a(i-1) | d(i)  | θ(i)
------|--------|--------|-------|--------
1     | 0°     | 0      | 360mm | θ1
2     | -90°   | 0      | 0     | θ2
3     | 90°    | 0      | 420mm | θ3
4     | 90°    | 0      | 0     | θ4
5     | -90°   | 0      | 400mm | θ5
6     | -90°   | 0      | 0     | θ6
7     | 90°    | 0      | 126mm | θ7
```

**Control Interfaces**:
- **Primary**: KUKA Sunrise.OS (Java-based)
- **FRI (Fast Robot Interface)**: Real-time control at 1 kHz
- **Communication**: TCP/IP, EtherCAT, PROFINET
- **Safety**: Integrated torque sensors in all 7 joints
- **Collision Detection**: Built-in collision detection and reaction

**Media Flange Options**:
- Touch Pneumatic
- Touch Electrical
- IO Pneumatic
- Mediaflange extensions for welding torch mounting

### 2. Intel RealSense D455 Camera

**Vision Specifications**:
- **Type**: Stereo depth camera with RGB
- **Depth Technology**: Active IR stereo
- **Depth Range**: 0.6m - 6m (optimal: 0.6m - 4m)
- **Depth Accuracy**: <2% at 4m distance
- **Depth FOV**: 87° × 58°
- **Depth Resolution**: Up to 1280×720
- **Frame Rate**: Up to 90 fps

**RGB Camera**:
- **Resolution**: 1920×1080 (Full HD)
- **FOV**: 86° × 57°
- **Shutter Type**: Global shutter (improved sync with depth)
- **Frame Rate**: Up to 30 fps

**IMU (Inertial Measurement Unit)**:
- **Accelerometer**: 6-axis IMU
- **Gyroscope**: 6-axis IMU
- **Purpose**: Motion tracking, depth refinement

**Interface & Power**:
- **Connection**: USB 3.1 Type-C (Gen 1)
- **Power**: USB-powered (no external power needed)
- **Dimensions**: 124mm × 29mm × 26mm
- **Weight**: ~124g

**Software Support**:
- Intel RealSense SDK 2.0
- ROS/ROS2 wrapper (official support)
- Python, C++, C#, Unity, Unreal bindings
- OpenCV compatibility

### 3. Computing Hardware

**Development Workstation**:
```yaml
CPU: AMD Ryzen 9 7950X or Intel Core i9-13900K
  - 16+ cores for parallel processing
  - Minimum: 8 cores for development

GPU: NVIDIA RTX 4080 or RTX 4090
  - Required for Isaac Sim
  - CUDA compute capability 7.0+
  - VRAM: 16GB minimum, 24GB recommended

RAM: 64GB DDR5
  - Minimum: 32GB for basic simulation
  - 64GB for complex scenes

Storage:
  - 2TB NVMe SSD (PCIe 4.0)
  - Additional 1TB for Isaac Sim assets

OS: Ubuntu 22.04 LTS or 24.04 LTS
  - Dual boot or dedicated machine
  - Windows WSL2 possible but not recommended
```

**Production Edge Computer** (for real robot):
```yaml
Option 1: Industrial PC
  - Intel Core i7 or Xeon processor
  - NVIDIA Quadro or RTX GPU
  - 32GB RAM
  - Fanless design
  - Wide temperature range

Option 2: NVIDIA Jetson AGX Orin
  - ARM-based edge AI platform
  - 275 TOPS AI performance
  - 64GB unified memory
  - Compact form factor
  - Native Isaac ROS2 support
```

### 4. Welding Equipment

**Arc Welding Setup** (Recommended):
```yaml
Welding Power Source:
  - Fronius TPS/i or TransPuls Synergic
  - MIG/MAG or TIG capable
  - Digital communication interface
  - Adaptive arc control

Welding Torch:
  - Robotic MIG torch (air or water-cooled)
  - Collision sensor integration
  - Quick-change TCP adapters
  - Wire diameter: 0.8-1.2mm

Wire Feeder:
  - Synchronized with robot motion
  - Digital communication
  - Buffer system for smooth feeding

Gas Supply:
  - Ar/CO2 mixture (typical: 80/20)
  - Flow rate: 10-15 L/min
  - Pressure regulator
```

### 5. Additional Components

**Mounting & Integration**:
- Camera mounting bracket (custom, 3D printable)
- Torch mounting flange adapter
- Cable management system
- Calibration target (checkerboard or AprilTag)

**Safety Equipment**:
- Emergency stop buttons (compliant with ISO 13850)
- Light curtains or safety scanner
- Welding fume extraction
- Arc flash protection shields
- Collision detection integration

**Workpiece Handling** (Optional):
- 2-axis positioner or turntable
- Fixture/jig system
- Part presence sensors

---

## Software Stack

### Core Technologies

```yaml
Operating System:
  - Ubuntu 22.04 LTS (for ROS2 Humble)
  - Ubuntu 24.04 LTS (for ROS2 Jazzy)

ROS 2 Distribution:
  - Primary: ROS2 Humble Hawksbill (LTS until 2027)
  - Alternative: ROS2 Jazzy Jalisco (latest)
  - rmw_implementation: rmw_fastrtps_cpp (default)

NVIDIA Isaac Platform:
  - Isaac Sim 2024.1 or later (OpenUSD-based)
  - Isaac ROS2 packages
  - Omniverse Nucleus (optional, for asset management)
  
Python:
  - Version: 3.11 (Isaac Sim requirement)
  - Virtual environment: conda or venv
```

### Essential Python Packages

```python
# requirements.txt

# Core Scientific Computing
numpy>=1.24.0
scipy>=1.11.0
matplotlib>=3.7.0

# 3D Processing & Point Cloud
open3d>=0.17.0              # 3D data processing
trimesh>=4.0.0              # Mesh operations
pyvista>=0.42.0             # 3D visualization
pyrealsense2>=2.55.0        # RealSense SDK wrapper

# Computer Vision
opencv-python>=4.8.0
opencv-contrib-python>=4.8.0
scikit-image>=0.21.0

# Robotics & Kinematics
roboticstoolbox-python>=1.1.0
spatialmath-python>=1.1.0
swift-sim>=1.1.0            # Robotics simulator
ikpy>=3.3.0                 # IK solver

# ROS2 Python Bindings (install via apt, not pip)
# sudo apt install ros-humble-rclpy
# sudo apt install ros-humble-geometry-msgs
# sudo apt install ros-humble-sensor-msgs
# sudo apt install ros-humble-std-msgs
# sudo apt install ros-humble-tf2-ros

# Visualization & GUI
plotly>=5.17.0
dash>=2.14.0
flask>=3.0.0
flask-socketio>=5.3.0

# Configuration Management
pyyaml>=6.0.1
toml>=0.10.2
python-dotenv>=1.0.0

# Machine Learning (Optional)
scikit-learn>=1.3.0
torch>=2.1.0                # PyTorch for neural networks
tensorboard>=2.15.0         # Training visualization

# Utilities
tqdm>=4.66.0                # Progress bars
loguru>=0.7.0               # Enhanced logging
click>=8.1.0                # CLI framework
```

### ROS2 Packages (install via apt)

```bash
# Core ROS2 packages
sudo apt install ros-humble-desktop-full

# Robot Description & Visualization
sudo apt install ros-humble-joint-state-publisher
sudo apt install ros-humble-robot-state-publisher
sudo apt install ros-humble-rviz2
sudo apt install ros-humble-xacro

# Motion Planning
sudo apt install ros-humble-moveit
sudo apt install ros-humble-moveit-visual-tools
sudo apt install ros-humble-pilz-industrial-motion-planner

# Vision & Perception
sudo apt install ros-humble-cv-bridge
sudo apt install ros-humble-image-transport
sudo apt install ros-humble-compressed-image-transport
sudo apt install ros-humble-realsense2-camera
sudo apt install ros-humble-vision-msgs

# Control
sudo apt install ros-humble-ros2-control
sudo apt install ros-humble-ros2-controllers
sudo apt install ros-humble-joint-trajectory-controller

# Navigation & TF
sudo apt install ros-humble-tf2-tools
sudo apt install ros-humble-tf2-ros
sudo apt install ros-humble-tf2-geometry-msgs

# Diagnostics & Tools
sudo apt install ros-humble-rqt
sudo apt install ros-humble-rqt-common-plugins
sudo apt install ros-humble-diagnostic-updater

# Isaac Sim specific
# These will be in your Isaac ROS workspace
# isaac_ros_visual_slam
# isaac_ros_image_pipeline
# isaac_ros_apriltag
```

### Isaac Sim Installation

```bash
# Download Isaac Sim from NVIDIA Omniverse
# https://developer.nvidia.com/isaac-sim

# Install Omniverse Launcher
# Download Isaac Sim through launcher

# Set environment variables
export ISAAC_SIM_PATH="$HOME/isaacsim"
export ROS_DISTRO=humble
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp

# Enable ROS2 bridge in Isaac Sim
# Method 1: Through App Selector
$ISAAC_SIM_PATH/isaac-sim.selector.sh

# Method 2: Command line
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ISAAC_SIM_PATH/exts/isaacsim.ros2.core/humble/lib
```

---

## System Architecture

### High-Level System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      SIMULATION LAYER (Isaac Sim)                │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │ Robot Model  │  │ Environment  │  │ Physics Engine      │   │
│  │ (URDF/USD)   │  │ (Workpieces) │  │ (PhysX)            │   │
│  └──────────────┘  └──────────────┘  └─────────────────────┘   │
│                           │                                      │
│                  ┌────────▼─────────┐                           │
│                  │  ROS2 Bridge     │                           │
│                  │  (isaac.ros2)    │                           │
│                  └────────┬─────────┘                           │
└───────────────────────────┼──────────────────────────────────────┘
                            │
┌───────────────────────────▼──────────────────────────────────────┐
│                      ROS2 MIDDLEWARE                             │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │           Topics, Services, Actions (DDS)                 │   │
│  └──────────────────────────────────────────────────────────┘   │
└───────────────────────────┬──────────────────────────────────────┘
                            │
┌───────────────────────────▼──────────────────────────────────────┐
│                   APPLICATION LAYER (Python/C++)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │ 3D Vision    │  │ Path Planning│  │ Motion Control      │   │
│  │ Node         │  │ Node         │  │ Node                │   │
│  └──────┬───────┘  └──────┬───────┘  └─────────┬───────────┘   │
│         │                  │                     │               │
│  ┌──────▼──────────────────▼─────────────────────▼─────────┐   │
│  │         Welding Coordination & State Machine              │   │
│  └───────────────────────────────────────────────────────────┘  │
└───────────────────────────┬──────────────────────────────────────┘
                            │
┌───────────────────────────▼──────────────────────────────────────┐
│                    HARDWARE LAYER (Real Robot)                   │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │ KUKA iiwa    │  │ RealSense    │  │ Welding Controller  │   │
│  │ FRI Interface│  │ D455         │  │                     │   │
│  └──────────────┘  └──────────────┘  └─────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

### ROS2 Node Architecture

```
                    ┌─────────────────────┐
                    │  /camera/camera     │
                    │  (RealSense Node)   │
                    └──────────┬──────────┘
                               │
                    /camera/depth/image_rect_raw
                    /camera/color/image_raw
                    /camera/aligned_depth_to_color/image_raw
                               │
                    ┌──────────▼──────────┐
                    │  /scan_processor    │
                    │  (3D Reconstruction)│
                    └──────────┬──────────┘
                               │
                         /pointcloud2
                         /mesh
                               │
                    ┌──────────▼──────────┐
                    │  /path_planner      │
                    │  (Weld Path Gen)    │
                    └──────────┬──────────┘
                               │
                      /weld_trajectory
                      /process_parameters
                               │
                    ┌──────────▼──────────┐
                    │  /iiwa_controller   │
                    │  (Motion Control)   │
                    └──────────┬──────────┘
                               │
                    /joint_trajectory_controller/
                      follow_joint_trajectory
                               │
              ┌────────────────┴────────────────┐
              │                                  │
   ┌──────────▼──────────┐          ┌───────────▼──────────┐
   │  /isaac_sim_robot   │          │  /iiwa_hardware      │
   │  (Simulation)       │    OR    │  (Real Robot FRI)    │
   └─────────────────────┘          └──────────────────────┘
```

---

## Development Roadmap

### Phase 1: Foundation & Simulation Setup (Weeks 1-4)

#### Week 1: Environment Setup & Isaac Sim Installation

**Objectives**:
- Set up development workstation
- Install Ubuntu 24.04 LTS
- Install NVIDIA drivers and CUDA
- Install Isaac Sim
- Install ROS2 Jazzy

**Tasks**:
```bash
# Day 1-2: OS and Driver Installation
□ Install Ubuntu 24.04 LTS
□ Update system packages
□ Install NVIDIA driver (version 550+)
□ Install CUDA Toolkit 12.x
□ Verify GPU functionality (nvidia-smi)

# Day 3-4: Isaac Sim Installation
□ Install Omniverse Launcher
□ Download Isaac Sim 2024.x
□ Configure Isaac Sim settings
□ Test Isaac Sim startup
□ Enable ROS2 bridge extension

# Day 5: ROS2 Installation
□ Install ROS2 Jazzy from packages
□ Set up ROS2 workspace structure
□ Install ROS2 development tools
□ Create initial package layout
□ Test ROS2 communication

# Day 6-7: Project Setup
□ Create Git repository
□ Set up project directory structure
□ Install Python dependencies
□ Configure virtual environment
□ Write initial documentation
□ Set up CI/CD basics (GitHub Actions)
```

**Project Structure**:
```
kuka_welding_ws/
├── src/
│   ├── kuka_iiwa_description/    # Robot URDF/XACRO
│   ├── kuka_iiwa_control/        # Controllers & FRI interface
│   ├── welding_vision/           # RealSense & 3D processing
│   ├── welding_planning/         # Path generation
│   ├── welding_execution/        # Motion control & coordination
│   └── welding_interfaces/       # Custom messages & services
├── isaac_sim/
│   ├── scenes/                   # USD scene files
│   ├── assets/                   # 3D models
│   └── scripts/                  # Python automation scripts
├── config/                       # Configuration files
├── launch/                       # Launch files
├── tests/                        # Unit and integration tests
├── docs/                         # Documentation
└── tools/                        # Utility scripts
```

**Deliverables**:
- ✅ Fully configured development environment
- ✅ Working Isaac Sim installation with ROS2 bridge
- ✅ Initial Git repository with project structure
- ✅ Documentation: installation guide, architecture overview

---

#### Week 2: KUKA iiwa Robot Model & Isaac Sim Integration

**Objectives**:
- Create URDF/XACRO model for KUKA iiwa 14
- Convert to USD format for Isaac Sim
- Implement forward kinematics
- Test robot visualization in Isaac Sim and RViz2

**Tasks**:
```bash
# Day 1-2: URDF Model Creation
□ Research KUKA iiwa 14 specifications
□ Create base URDF with all 7 joints
□ Define link geometries (simplified boxes first)
□ Set joint limits and dynamics properties
□ Add collision meshes
□ Test URDF validity (check_urdf)

# Day 3-4: Visual Meshes & Materials
□ Download or create STL/OBJ meshes for links
□ Add visual meshes to URDF
□ Configure materials (colors, textures)
□ Test in RViz2
□ Optimize mesh complexity

# Day 5-6: USD Conversion & Isaac Sim Import
□ Convert URDF to USD using Isaac Sim tools
□ Import robot into Isaac Sim scene
□ Configure physics properties
□ Add joint drives (position/velocity control)
□ Test articulation in Isaac Sim

# Day 7: Forward Kinematics Implementation
□ Implement FK using DH parameters
□ Write Python class for FK calculations
□ Verify against known poses
□ Create visualization tools
□ Write unit tests
```

**URDF Example** (`kuka_iiwa_14.urdf.xacro`):
```xml
<?xml version="1.0"?>
<robot name="iiwa14" xmlns:xacro="http://www.ros.org/wiki/xacro">
  
  <!-- Constants -->
  <xacro:property name="d1" value="0.36"/>  <!-- Base to A2 -->
  <xacro:property name="d3" value="0.42"/>  <!-- A2 to A4 -->
  <xacro:property name="d5" value="0.40"/>  <!-- A4 to A6 -->
  <xacro:property name="d7" value="0.126"/> <!-- A6 to flange -->
  
  <!-- Base Link -->
  <link name="iiwa_link_0">
    <visual>
      <geometry>
        <mesh filename="package://kuka_iiwa_description/meshes/link_0.stl"/>
      </geometry>
      <material name="Grey"/>
    </visual>
    <collision>
      <geometry>
        <mesh filename="package://kuka_iiwa_description/meshes/link_0.stl"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="5.0"/>
      <inertia ixx="0.05" ixy="0" ixz="0" iyy="0.06" iyz="0" izz="0.03"/>
    </inertial>
  </link>
  
  <!-- Joint 1 -->
  <joint name="iiwa_joint_1" type="revolute">
    <parent link="iiwa_link_0"/>
    <child link="iiwa_link_1"/>
    <origin xyz="0 0 ${d1}" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit lower="${-170*pi/180}" upper="${170*pi/180}" 
           effort="320" velocity="${85*pi/180}"/>
  </joint>
  
  <!-- Continue for all 7 joints... -->
  
</robot>
```

**Forward Kinematics Code**:
```python
# src/kuka_iiwa_control/kuka_iiwa_control/kinematics.py

import numpy as np
from spatialmath import SE3
from typing import List, Tuple

class IIWAKinematics:
    """Forward and Inverse Kinematics for KUKA iiwa 14 R820"""
    
    # Modified DH parameters [alpha, a, d, theta_offset]
    DH_PARAMS = [
        [0,      0,     0.36,  0],  # Joint 1
        [-np.pi/2, 0,   0,     0],  # Joint 2
        [np.pi/2,  0,   0.42,  0],  # Joint 3
        [np.pi/2,  0,   0,     0],  # Joint 4
        [-np.pi/2, 0,   0.40,  0],  # Joint 5
        [-np.pi/2, 0,   0,     0],  # Joint 6
        [np.pi/2,  0,   0.126, 0],  # Joint 7
    ]
    
    def __init__(self):
        self.n_joints = 7
        
    def dh_transform(self, alpha: float, a: float, d: float, 
                     theta: float) -> np.ndarray:
        """
        Compute transformation matrix from DH parameters
        Using Modified DH convention
        """
        ct = np.cos(theta)
        st = np.sin(theta)
        ca = np.cos(alpha)
        sa = np.sin(alpha)
        
        return np.array([
            [ct,    -st,    0,      a],
            [st*ca, ct*ca,  -sa,    -d*sa],
            [st*sa, ct*sa,  ca,     d*ca],
            [0,     0,      0,      1]
        ])
    
    def forward_kinematics(self, joint_angles: List[float]) -> SE3:
        """
        Compute forward kinematics for given joint angles
        
        Args:
            joint_angles: List of 7 joint angles in radians
            
        Returns:
            SE3 object representing end-effector pose
        """
        assert len(joint_angles) == 7, "Must provide 7 joint angles"
        
        T = np.eye(4)  # Initialize with identity
        
        for i, (alpha, a, d, theta_offset) in enumerate(self.DH_PARAMS):
            theta = joint_angles[i] + theta_offset
            T_i = self.dh_transform(alpha, a, d, theta)
            T = T @ T_i
        
        return SE3(T)
    
    def jacobian(self, joint_angles: List[float]) -> np.ndarray:
        """
        Compute geometric Jacobian matrix
        
        Returns:
            6x7 Jacobian matrix [v_linear; v_angular]
        """
        # Implementation using spatial algebra
        # For 7-DOF, this is crucial for null-space control
        pass
```

**Deliverables**:
- ✅ Complete URDF model of KUKA iiwa 14
- ✅ USD model imported in Isaac Sim
- ✅ Working forward kinematics module
- ✅ Visualization in RViz2 and Isaac Sim
- ✅ Unit tests for kinematics

---

#### Week 3: RealSense D455 Integration & Point Cloud Processing

**Objectives**:
- Integrate RealSense D455 in Isaac Sim
- Set up ROS2 camera drivers
- Implement point cloud capture and filtering
- Create basic 3D reconstruction pipeline

**Tasks**:
```bash
# Day 1-2: RealSense in Isaac Sim
□ Add simulated RealSense D455 to scene
□ Configure camera intrinsics to match real D455
□ Set up depth and RGB publishers
□ Test camera feed in RViz2
□ Calibrate simulated camera

# Day 3-4: ROS2 Camera Integration
□ Install realsense-ros package
□ Create launch file for camera node
□ Configure camera parameters
□ Test point cloud generation
□ Implement camera-robot calibration stub

# Day 5-6: Point Cloud Processing
□ Implement point cloud capture
□ Add statistical outlier removal
□ Implement voxel downsampling
□ Create plane segmentation (remove table)
□ Visualize processed point clouds

# Day 7: 3D Reconstruction Pipeline
□ Implement ICP registration for multiple views
□ Create mesh reconstruction (Poisson/Ball-Pivoting)
□ Test with simple objects
□ Optimize performance
□ Write integration tests
```

**RealSense Isaac Sim Setup**:
```python
# isaac_sim/scripts/add_realsense_camera.py

from omni.isaac.core import World
from omni.isaac.sensor import Camera
from omni.isaac.core.utils.stage import add_reference_to_stage
import omni

# Create Isaac Sim world
world = World()

# Add RealSense D455 camera to robot
camera_path = "/World/iiwa14/camera_mount/realsense_d455"

# RGB Camera
rgb_camera = Camera(
    prim_path=f"{camera_path}/rgb",
    resolution=(1920, 1080),
    frequency=30,
    position=np.array([0, 0, 0.1]),  # Offset from flange
    orientation=np.array([1, 0, 0, 0])
)

# Depth Camera
depth_camera = Camera(
    prim_path=f"{camera_path}/depth",
    resolution=(1280, 720),
    frequency=90,
    position=np.array([0, 0, 0.1]),
    orientation=np.array([1, 0, 0, 0])
)

# Set depth camera specific properties
depth_camera.add_depth_data_to_frame()
```

**Point Cloud Processing Node**:
```python
# src/welding_vision/welding_vision/pointcloud_processor.py

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import PointCloud2, Image
from cv_bridge import CvBridge
import open3d as o3d
import numpy as np

class PointCloudProcessor(Node):
    def __init__(self):
        super().__init__('pointcloud_processor')
        
        # Subscriptions
        self.depth_sub = self.create_subscription(
            Image,
            '/camera/depth/image_rect_raw',
            self.depth_callback,
            10
        )
        
        self.rgb_sub = self.create_subscription(
            Image,
            '/camera/color/image_raw',
            self.rgb_callback,
            10
        )
        
        # Publishers
        self.pc_pub = self.create_publisher(
            PointCloud2,
            '/processed_pointcloud',
            10
        )
        
        self.bridge = CvBridge()
        self.latest_depth = None
        self.latest_rgb = None
        
        # Camera intrinsics (RealSense D455)
        self.fx = 636.6  # Focal length x
        self.fy = 636.6  # Focal length y
        self.cx = 640.0  # Principal point x
        self.cy = 360.0  # Principal point y
        
    def depth_callback(self, msg):
        self.latest_depth = self.bridge.imgmsg_to_cv2(msg, 
                                                       desired_encoding='passthrough')
        self.process_rgbd()
    
    def rgb_callback(self, msg):
        self.latest_rgb = self.bridge.imgmsg_to_cv2(msg, 
                                                     desired_encoding='bgr8')
    
    def process_rgbd(self):
        if self.latest_depth is None or self.latest_rgb is None:
            return
        
        # Create Open3D RGBD image
        depth_o3d = o3d.geometry.Image(self.latest_depth)
        rgb_o3d = o3d.geometry.Image(self.latest_rgb)
        
        rgbd = o3d.geometry.RGBDImage.create_from_color_and_depth(
            rgb_o3d, depth_o3d,
            depth_scale=1000.0,  # mm to m
            depth_trunc=4.0,     # 4m max depth
            convert_rgb_to_intensity=False
        )
        
        # Create point cloud
        intrinsic = o3d.camera.PinholeCameraIntrinsic(
            1280, 720, self.fx, self.fy, self.cx, self.cy
        )
        
        pcd = o3d.geometry.PointCloud.create_from_rgbd_image(
            rgbd, intrinsic
        )
        
        # Filter point cloud
        pcd = self.filter_pointcloud(pcd)
        
        # Publish
        self.publish_pointcloud(pcd)
    
    def filter_pointcloud(self, pcd):
        """Apply filtering to clean point cloud"""
        # Statistical outlier removal
        pcd, _ = pcd.remove_statistical_outlier(
            nb_neighbors=20,
            std_ratio=2.0
        )
        
        # Voxel downsampling
        pcd = pcd.voxel_down_sample(voxel_size=0.002)  # 2mm voxels
        
        # Estimate normals
        pcd.estimate_normals(
            search_param=o3d.geometry.KDTreeSearchParamHybrid(
                radius=0.01, max_nn=30
            )
        )
        
        return pcd
    
    def publish_pointcloud(self, pcd):
        # Convert Open3D to ROS2 PointCloud2
        # Implementation using sensor_msgs_py
        pass

def main(args=None):
    rclpy.init(args=args)
    node = PointCloudProcessor()
    rclpy.spin(node)
    rclpy.shutdown()
```

**Deliverables**:
- ✅ RealSense D455 integrated in Isaac Sim
- ✅ ROS2 camera drivers configured
- ✅ Point cloud processing pipeline
- ✅ Basic 3D reconstruction capability
- ✅ Visualization tools

---

#### Week 4: Basic Motion Control & Isaac Sim Testing

**Objectives**:
- Implement joint trajectory control
- Create ROS2 controllers for iiwa
- Test motion in Isaac Sim
- Validate kinematics accuracy

**Tasks**:
```bash
# Day 1-2: ROS2 Control Setup
□ Configure ros2_control for iiwa
□ Implement JointTrajectoryController
□ Create controller configuration files
□ Test joint position control in sim

# Day 3-4: Motion Planning Interface
□ Set up MoveIt2 (optional for now)
□ Create simple trajectory generators
□ Implement velocity/acceleration limits
□ Test smooth motion execution

# Day 5-6: Isaac Sim Integration Testing
□ Test robot motion in Isaac Sim
□ Validate physics simulation
□ Check collision detection
□ Measure motion accuracy

# Day 7: Documentation & Review
□ Document all Week 1-4 work
□ Create usage examples
□ Write troubleshooting guide
□ Phase 1 demo video
```

**Controller Configuration**:
```yaml
# config/iiwa_controllers.yaml

controller_manager:
  ros__parameters:
    update_rate: 100  # Hz
    
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster
    
    joint_trajectory_controller:
      type: joint_trajectory_controller/JointTrajectoryController

joint_trajectory_controller:
  ros__parameters:
    joints:
      - iiwa_joint_1
      - iiwa_joint_2
      - iiwa_joint_3
      - iiwa_joint_4
      - iiwa_joint_5
      - iiwa_joint_6
      - iiwa_joint_7
    
    command_interfaces:
      - position
    
    state_interfaces:
      - position
      - velocity
    
    state_publish_rate: 50.0
    action_monitor_rate: 20.0
    
    constraints:
      stopped_velocity_tolerance: 0.01
      goal_time: 0.5
```

**Deliverables**:
- ✅ Working motion control in Isaac Sim
- ✅ ROS2 control interface configured
- ✅ Kinematics validation complete
- ✅ Phase 1 documentation
- ✅ Demo of robot + camera in simulation

---

### Phase 2: Path Planning & Weld Detection (Weeks 5-8)

#### Week 5-6: Edge Detection & Weld Seam Extraction

*[Continued in next section due to length...]*

---

## Key Technical Challenges & Solutions

### Challenge 1: 7-DOF Redundancy Resolution

**Problem**: KUKA iiwa has 7 DOF, meaning infinite solutions exist for most end-effector poses.

**Solution**:
```python
def redundancy_resolution(self, target_pose, current_joints, method='nullspace'):
    """
    Resolve redundancy using null-space optimization
    
    Methods:
      - 'nullspace': Optimize secondary objective in null space
      - 'elbow_angle': Control elbow configuration
      - 'manipulability': Maximize manipulability index
    """
    if method == 'nullspace':
        # Use null-space to minimize joint deviation
        J = self.jacobian(current_joints)  # 6x7 Jacobian
        J_pinv = np.linalg.pinv(J)
        
        # Null-space projector
        N = np.eye(7) - J_pinv @ J
        
        # Secondary objective: stay close to home position
        home_joints = np.zeros(7)
        q_null = N @ (home_joints - current_joints)
        
        return q_null
```

### Challenge 2: Real-time Camera-Robot Calibration

**Hand-Eye Calibration**:
- Use AprilTag or ArUco markers
- Collect 10-15 robot poses
- Solve AX = XB problem
- Validate reprojection error

### Challenge 3: Sim-to-Real Transfer

**Domain Randomization in Isaac Sim**:
- Vary lighting conditions
- Add sensor noise
- Randomize object poses
- Simulate welding arc effects

---

## Testing & Validation

### Unit Tests
```python
# tests/test_kinematics.py

import pytest
from kuka_iiwa_control.kinematics import IIWAKinematics

def test_forward_kinematics_home():
    """Test FK at home position"""
    kin = IIWAKinematics()
    joints = [0, 0, 0, 0, 0, 0, 0]
    pose = kin.forward_kinematics(joints)
    
    # Expected position at home
    expected_z = 0.36 + 0.42 + 0.40 + 0.126  # Sum of d values
    assert abs(pose.t[2] - expected_z) < 0.001
```

### Integration Tests
- Camera → Point Cloud pipeline
- Point Cloud → Mesh reconstruction
- Mesh → Path generation
- Path → Motion execution

### System Tests
- Full welding workflow in simulation
- Accuracy measurements
- Timing and performance benchmarks

---

## Budget Estimate

| Item | Cost (USD) | Notes |
|------|------------|-------|
| **Hardware** | | |
| KUKA iiwa 14 R820 | $80,000 | New from KUKA |
| Intel RealSense D455 | $600 | Standard price |
| Welding equipment | $10,000 | Power source + torch |
| Computing workstation | $5,000 | RTX 4090 build |
| Edge computer (Jetson) | $2,000 | For deployment |
| Mounting & fixtures | $1,000 | Custom brackets |
| **Software** | | |
| Isaac Sim license | $0 | Free for developers |
| ROS2 | $0 | Open source |
| KUKA Sunrise.OS | Included | With robot |
| **Development** | | |
| Senior Robotics Engineer (30 weeks) | $120,000 | $4,000/week |
| Software Developer (30 weeks) | $90,000 | $3,000/week |
| **Total** | **~$308,600** | |

---

## Success Criteria

1. ✅ Simulate complete welding workflow in Isaac Sim
2. ✅ Achieve <0.5mm TCP positioning accuracy
3. ✅ Successfully transfer from sim to real robot
4. ✅ Detect and correct for ±5mm part deviations
5. ✅ Generate weld paths in <30 seconds
6. ✅ Complete documentation and training materials

---

## Next Steps

After completing this assignment, the system will be ready for:
1. Real hardware deployment
2. Production welding trials
3. Quality inspection integration
4. Multi-robot coordination
5. Cloud connectivity and monitoring

---

**End of Assignment Document**

*For questions or clarification, please refer to the detailed technical modules or contact the development team.*

