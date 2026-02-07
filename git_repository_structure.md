# Git Repository Structure
## Robot-Agnostic Welding Automation System

**Organization**: Your organization name  
**Repository Strategy**: Monorepo with clear package separation  
**Version Control**: Git with GitHub/GitLab  

---

## Repository Layout

```
welding-automation/
├── .github/                          # GitHub Actions CI/CD
│   ├── workflows/
│   │   ├── ci.yml                   # Continuous Integration
│   │   ├── docker-build.yml         # Docker image builds
│   │   └── documentation.yml        # Auto-generate docs
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   └── robot_support.md         # New robot integration
│   └── pull_request_template.md
│
├── docs/                             # Documentation
│   ├── architecture/
│   │   ├── system_overview.md
│   │   ├── robot_agnostic_design.md
│   │   └── data_flow.md
│   ├── tutorials/
│   │   ├── getting_started.md
│   │   ├── isaac_sim_setup.md
│   │   ├── kuka_deployment.md
│   │   └── adding_new_robot.md
│   ├── api/
│   │   ├── vision_api.md
│   │   ├── planning_api.md
│   │   └── execution_api.md
│   └── img/                         # Diagrams and screenshots
│
├── docker/                           # Docker configurations
│   ├── Dockerfile.dev               # Development environment
│   ├── Dockerfile.sim               # Isaac Sim + ROS2
│   ├── Dockerfile.deploy            # Production deployment
│   └── docker-compose.yml           # Multi-container setup
│
├── config/                           # Configuration files
│   ├── robots/                      # Robot-specific configs
│   │   ├── iiwa14.yaml
│   │   ├── iiwa7.yaml
│   │   ├── ur10e.yaml
│   │   ├── ur5e.yaml
│   │   └── template.yaml            # Template for new robots
│   ├── cameras/
│   │   ├── realsense_d455.yaml
│   │   ├── realsense_d435.yaml
│   │   └── camera_calibration/
│   ├── welding/
│   │   ├── materials.yaml           # Welding parameters database
│   │   ├── joint_types.yaml
│   │   └── torch_profiles.yaml
│   └── simulation/
│       ├── isaac_sim.yaml
│       └── gazebo.yaml
│
├── src/                              # ROS2 packages (robot-agnostic)
│   ├── welding_interfaces/          # Custom messages/services/actions
│   │   ├── msg/
│   │   │   ├── WeldSeam.msg
│   │   │   ├── WeldSeamArray.msg
│   │   │   ├── WeldStatus.msg
│   │   │   ├── ProcessParameters.msg
│   │   │   └── DeviationCorrection.msg
│   │   ├── srv/
│   │   │   ├── DetectSeams.srv
│   │   │   ├── GenerateWeldPath.srv
│   │   │   └── CalibrateCamera.srv
│   │   ├── action/
│   │   │   ├── ExecuteWeld.action
│   │   │   ├── ScanWorkpiece.action
│   │   │   └── WeldControl.action
│   │   ├── CMakeLists.txt
│   │   └── package.xml
│   │
│   ├── welding_vision/               # 3D vision & scanning
│   │   ├── welding_vision/          # Python package
│   │   │   ├── __init__.py
│   │   │   ├── pointcloud_processor.py
│   │   │   ├── seam_detector.py
│   │   │   ├── mesh_reconstructor.py
│   │   │   ├── camera_calibration.py
│   │   │   └── utils/
│   │   │       ├── filters.py
│   │   │       ├── transforms.py
│   │   │       └── visualization.py
│   │   ├── launch/
│   │   │   ├── vision_pipeline.launch.py
│   │   │   └── calibration.launch.py
│   │   ├── config/
│   │   │   └── vision_params.yaml
│   │   ├── test/
│   │   │   ├── test_pointcloud.py
│   │   │   ├── test_seam_detection.py
│   │   │   └── test_data/
│   │   ├── CMakeLists.txt
│   │   ├── package.xml
│   │   └── README.md
│   │
│   ├── welding_planning/             # Path planning
│   │   ├── welding_planning/
│   │   │   ├── __init__.py
│   │   │   ├── path_generator.py
│   │   │   ├── torch_orientation.py
│   │   │   ├── trajectory_optimizer.py
│   │   │   ├── collision_checker.py
│   │   │   └── kinematics/
│   │   │       ├── robot_model.py
│   │   │       ├── ik_solver.py
│   │   │       └── fk_solver.py
│   │   ├── launch/
│   │   │   └── planning.launch.py
│   │   ├── config/
│   │   │   ├── planning_params.yaml
│   │   │   └── torch_params.yaml
│   │   ├── test/
│   │   │   ├── test_path_generation.py
│   │   │   ├── test_kinematics.py
│   │   │   └── test_torch_orientation.py
│   │   ├── CMakeLists.txt
│   │   ├── package.xml
│   │   └── README.md
│   │
│   ├── welding_execution/            # Welding coordination
│   │   ├── welding_execution/
│   │   │   ├── __init__.py
│   │   │   ├── welding_coordinator.py
│   │   │   ├── state_machine.py
│   │   │   ├── trajectory_executor.py
│   │   │   ├── welder_controller.py
│   │   │   ├── deviation_monitor.py
│   │   │   └── safety/
│   │   │       ├── collision_monitor.py
│   │   │       └── emergency_stop.py
│   │   ├── launch/
│   │   │   └── execution.launch.py
│   │   ├── config/
│   │   │   ├── execution_params.yaml
│   │   │   └── safety_limits.yaml
│   │   ├── test/
│   │   │   ├── test_coordinator.py
│   │   │   └── test_state_machine.py
│   │   ├── CMakeLists.txt
│   │   ├── package.xml
│   │   └── README.md
│   │
│   ├── welding_bringup/              # System launch files
│   │   ├── launch/
│   │   │   ├── isaac_sim.launch.py
│   │   │   ├── mock.launch.py
│   │   │   ├── hardware.launch.py
│   │   │   ├── full_system.launch.py
│   │   │   └── robot_configs/
│   │   │       ├── iiwa14_welding.launch.py
│   │   │       ├── ur10e_welding.launch.py
│   │   │       └── generic_robot.launch.py
│   │   ├── config/
│   │   │   └── system_params.yaml
│   │   ├── rviz/
│   │   │   ├── welding_system.rviz
│   │   │   └── calibration.rviz
│   │   ├── CMakeLists.txt
│   │   ├── package.xml
│   │   └── README.md
│   │
│   └── welding_utils/                # Common utilities
│       ├── welding_utils/
│       │   ├── __init__.py
│       │   ├── config_loader.py
│       │   ├── robot_factory.py
│       │   ├── logger.py
│       │   ├── transforms.py
│       │   └── math_utils.py
│       ├── test/
│       │   └── test_utils.py
│       ├── CMakeLists.txt
│       ├── package.xml
│       └── README.md
│
├── robot_drivers/                    # Robot-specific integrations
│   ├── kuka_welding/                # KUKA-specific wrapper
│   │   ├── kuka_welding/
│   │   │   ├── __init__.py
│   │   │   ├── lbr_stack_adapter.py
│   │   │   ├── fri_monitor.py
│   │   │   └── iiwa_description/    # Extended URDF
│   │   │       ├── urdf/
│   │   │       │   └── iiwa14_welding.urdf.xacro
│   │   │       └── meshes/
│   │   ├── launch/
│   │   │   └── iiwa_hardware.launch.py
│   │   ├── config/
│   │   │   ├── iiwa14_controllers.yaml
│   │   │   └── fri_config.yaml
│   │   ├── CMakeLists.txt
│   │   ├── package.xml
│   │   └── README.md
│   │
│   ├── ur_welding/                   # Universal Robots wrapper
│   │   ├── ur_welding/
│   │   │   ├── __init__.py
│   │   │   ├── ur_adapter.py
│   │   │   └── ur_description/
│   │   ├── launch/
│   │   ├── config/
│   │   ├── CMakeLists.txt
│   │   ├── package.xml
│   │   └── README.md
│   │
│   └── robot_driver_template/        # Template for new robots
│       ├── README_TEMPLATE.md
│       └── template_files/
│
├── simulation/                       # Simulation assets
│   ├── isaac_sim/
│   │   ├── scenes/
│   │   │   ├── welding_cell.usd
│   │   │   ├── test_workpieces.usd
│   │   │   └── calibration_target.usd
│   │   ├── scripts/
│   │   │   ├── setup_scene.py
│   │   │   ├── spawn_robot.py
│   │   │   └── run_tests.py
│   │   └── assets/
│   │       ├── robots/
│   │       ├── workpieces/
│   │       └── environment/
│   │
│   └── gazebo/                       # Gazebo Classic/Ignition
│       ├── worlds/
│       ├── models/
│       └── plugins/
│
├── tests/                            # Integration & system tests
│   ├── integration/
│   │   ├── test_vision_planning.py
│   │   ├── test_planning_execution.py
│   │   └── test_full_workflow.py
│   ├── system/
│   │   ├── test_iiwa14_system.py
│   │   ├── test_ur10e_system.py
│   │   └── test_sim_to_real.py
│   ├── benchmarks/
│   │   ├── benchmark_ik_solver.py
│   │   ├── benchmark_path_planning.py
│   │   └── results/
│   └── fixtures/
│       ├── sample_pointclouds/
│       ├── sample_trajectories/
│       └── test_configs/
│
├── scripts/                          # Development scripts
│   ├── setup/
│   │   ├── install_dependencies.sh
│   │   ├── setup_workspace.sh
│   │   └── configure_robot.sh
│   ├── tools/
│   │   ├── calibrate_camera.py
│   │   ├── test_connection.py
│   │   ├── generate_urdf.py
│   │   └── benchmark.py
│   └── data/
│       ├── collect_training_data.py
│       └── process_logs.py
│
├── datasets/                         # Training & test data
│   ├── pointclouds/
│   │   ├── steel_butt_joints/
│   │   ├── aluminum_fillet/
│   │   └── stainless_lap/
│   ├── trajectories/
│   │   └── validated_paths/
│   └── calibration/
│       └── camera_robot_pairs/
│
├── models/                           # ML models (optional)
│   ├── seam_detection/
│   │   ├── cnn_model.pth
│   │   └── training_config.yaml
│   └── quality_prediction/
│
├── .gitignore
├── .gitattributes                   # LFS for large files
├── .pre-commit-config.yaml          # Code quality checks
├── .clang-format                     # C++ formatting
├── .pylintrc                         # Python linting
├── requirements.txt                  # Python dependencies
├── setup.py                          # Package installation
├── pyproject.toml                    # Modern Python config
├── README.md                         # Project overview
├── CONTRIBUTING.md                   # Contribution guidelines
├── LICENSE                           # Apache 2.0 / MIT
├── CHANGELOG.md                      # Version history
└── VERSION                           # Semantic versioning
```

---

## Repository Organization Strategy

### 1. Monorepo vs Multi-repo

**Chosen: Monorepo** ✅

**Advantages**:
- Single source of truth
- Atomic commits across packages
- Easier dependency management
- Simplified CI/CD
- Better discoverability

**Alternative**: Multi-repo (separate repos for vision, planning, execution)
- Only if teams are completely independent
- More complex to maintain consistency

### 2. Branching Strategy

**Git Flow Model**:

```
main (production-ready)
  ├── develop (integration branch)
  │   ├── feature/vision-pointcloud-filtering
  │   ├── feature/iiwa-lbr-stack-integration
  │   ├── feature/ur-robot-support
  │   ├── bugfix/trajectory-interpolation
  │   └── refactor/path-planning-optimization
  │
  ├── release/v1.0.0
  ├── release/v1.1.0
  │
  └── hotfix/critical-safety-issue
```

**Branch Naming Convention**:
- `feature/<short-description>` - New features
- `bugfix/<issue-number>-<description>` - Bug fixes
- `refactor/<component>-<description>` - Code improvements
- `docs/<what-changed>` - Documentation updates
- `test/<test-type>-<component>` - Test additions
- `robot/<robot-name>-<feature>` - Robot-specific work

### 3. Commit Message Convention

**Format**: `<type>(<scope>): <subject>`

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting, no code change
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks
- `perf`: Performance improvement
- `ci`: CI/CD changes

**Examples**:
```bash
git commit -m "feat(vision): add edge detection using dihedral angle method"
git commit -m "fix(planning): resolve IK solver convergence for 7-DOF"
git commit -m "docs(robot-agnostic): update architecture diagram"
git commit -m "robot(iiwa): integrate lbr-stack v2.0"
git commit -m "test(execution): add state machine unit tests"
```

### 4. Version Control Best Practices

**Semantic Versioning**: `MAJOR.MINOR.PATCH`

```
v1.0.0 - Initial release (KUKA iiwa 14 support)
v1.1.0 - Add UR10e support
v1.1.1 - Fix calibration bug
v2.0.0 - Breaking change: new ROS2 interface
```

**Git Tags**:
```bash
git tag -a v1.0.0 -m "Release v1.0.0: KUKA iiwa 14 + Isaac Sim"
git push origin v1.0.0
```

**Git LFS** (Large File Storage) for:
- Simulation assets (USD, STL, meshes)
- Point cloud datasets
- Trained models
- Documentation images/videos

```bash
# .gitattributes
*.usd filter=lfs diff=lfs merge=lfs -text
*.stl filter=lfs diff=lfs merge=lfs -text
*.ply filter=lfs diff=lfs merge=lfs -text
*.pth filter=lfs diff=lfs merge=lfs -text
*.onnx filter=lfs diff=lfs merge=lfs -text
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.bag filter=lfs diff=lfs merge=lfs -text
```

---

## CI/CD Pipeline

### GitHub Actions Workflows

**1. Continuous Integration** (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  build-and-test:
    runs-on: ubuntu-24.04
    strategy:
      matrix:
        ros_distro: [humble, jazzy]
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup ROS 2
        uses: ros-tooling/setup-ros@v0.7
        with:
          required-ros-distributions: ${{ matrix.ros_distro }}
      
      - name: Install dependencies
        run: |
          source /opt/ros/${{ matrix.ros_distro }}/setup.bash
          rosdep install --from-paths src -i -r -y
      
      - name: Build workspace
        run: |
          source /opt/ros/${{ matrix.ros_distro }}/setup.bash
          colcon build --symlink-install
      
      - name: Run tests
        run: |
          source /opt/ros/${{ matrix.ros_distro }}/setup.bash
          source install/setup.bash
          colcon test
          colcon test-result --verbose
      
      - name: Code coverage
        run: |
          pip install coverage
          coverage run -m pytest tests/
          coverage report
          coverage xml
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

**2. Docker Build** (`.github/workflows/docker-build.yml`)

```yaml
name: Docker Build

on:
  push:
    branches: [ main ]
    tags: [ 'v*' ]

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      
      - name: Login to DockerHub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      
      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          file: ./docker/Dockerfile.deploy
          push: true
          tags: |
            yourorg/welding-automation:latest
            yourorg/welding-automation:${{ github.sha }}
```

**3. Documentation** (`.github/workflows/documentation.yml`)

```yaml
name: Documentation

on:
  push:
    branches: [ main ]

jobs:
  docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install sphinx sphinx-rtd-theme
      
      - name: Build docs
        run: |
          cd docs
          make html
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs/_build/html
```

---

## Pre-commit Hooks

**`.pre-commit-config.yaml`**:

```yaml
repos:
  # Python formatting
  - repo: https://github.com/psf/black
    rev: 23.12.1
    hooks:
      - id: black
        language_version: python3.11
  
  # Python linting
  - repo: https://github.com/PyCQA/flake8
    rev: 7.0.0
    hooks:
      - id: flake8
        args: ['--max-line-length=100', '--ignore=E203,W503']
  
  # Import sorting
  - repo: https://github.com/PyCQA/isort
    rev: 5.13.2
    hooks:
      - id: isort
  
  # Type checking
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.8.0
    hooks:
      - id: mypy
        additional_dependencies: [types-all]
  
  # YAML formatting
  - repo: https://github.com/pre-commit/mirrors-prettier
    rev: v3.1.0
    hooks:
      - id: prettier
        types_or: [yaml, markdown]
  
  # Remove trailing whitespace
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
        args: ['--maxkb=1000']
  
  # C++ formatting
  - repo: https://github.com/pre-commit/mirrors-clang-format
    rev: v17.0.6
    hooks:
      - id: clang-format
        types_or: [c++, c]
```

**Install pre-commit**:
```bash
pip install pre-commit
pre-commit install
```

---

## README.md Template

```markdown
# Robot-Agnostic Welding Automation System

[![CI](https://github.com/yourorg/welding-automation/workflows/CI/badge.svg)](https://github.com/yourorg/welding-automation/actions)
[![codecov](https://codecov.io/gh/yourorg/welding-automation/branch/main/graph/badge.svg)](https://codecov.io/gh/yourorg/welding-automation)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-blue)](https://docs.ros.org/en/jazzy/)

Vision-guided robotic welding system with support for multiple robot platforms.

## Features

- 🤖 **Robot-Agnostic**: Works with KUKA, UR, ABB, FANUC, and more
- 👁️ **3D Vision**: Intel RealSense D455 for weld seam detection
- 🎯 **Automated Path Planning**: MoveIt2-based trajectory generation
- 🔄 **Adaptive Control**: Real-time deviation correction
- 🧪 **Simulation First**: Full Isaac Sim integration
- 📦 **Production Ready**: Docker deployment, CI/CD

## Supported Robots

- ✅ KUKA LBR iiwa 7/14 (via lbr-stack)
- ✅ Universal Robots UR3e/UR5e/UR10e
- 🚧 ABB IRB 1200/1600 (in progress)
- 📋 FANUC CRX (planned)

## Quick Start

### Prerequisites

- Ubuntu 24.04 LTS
- ROS 2 Jazzy
- NVIDIA GPU (for Isaac Sim)

### Installation

\`\`\`bash
# Clone repository
git clone https://github.com/yourorg/welding-automation.git
cd welding-automation

# Install dependencies
./scripts/setup/install_dependencies.sh

# Build workspace
colcon build --symlink-install

# Source workspace
source install/setup.bash
\`\`\`

### Run Simulation

\`\`\`bash
# Launch with KUKA iiwa 14 in Isaac Sim
ros2 launch welding_bringup isaac_sim.launch.py robot:=iiwa14

# In another terminal, run demo
ros2 launch welding_bringup demo_welding.launch.py
\`\`\`

### Deploy to Real Robot

\`\`\`bash
# Configure robot (one-time setup)
./scripts/setup/configure_robot.sh iiwa14

# Launch hardware
ros2 launch welding_bringup hardware.launch.py robot:=iiwa14
\`\`\`

## Documentation

- [Architecture Overview](docs/architecture/system_overview.md)
- [Getting Started Tutorial](docs/tutorials/getting_started.md)
- [API Reference](docs/api/)
- [Adding New Robots](docs/tutorials/adding_new_robot.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache License 2.0 - See [LICENSE](LICENSE)

## Citation

If you use this work in your research, please cite:

\`\`\`bibtex
@software{welding_automation_2026,
  title = {Robot-Agnostic Welding Automation System},
  author = {Your Name},
  year = {2026},
  url = {https://github.com/yourorg/welding-automation}
}
\`\`\`

## Acknowledgments

- [lbr-stack](https://github.com/lbr-stack/lbr_fri_ros2_stack) for KUKA integration
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac-sim) for simulation
- [MoveIt2](https://moveit.ros.org/) for motion planning
```

---

## Initial Repository Setup Commands

```bash
# 1. Initialize repository
mkdir welding-automation
cd welding-automation
git init
git checkout -b main

# 2. Create directory structure
mkdir -p .github/workflows
mkdir -p docs/{architecture,tutorials,api,img}
mkdir -p docker
mkdir -p config/{robots,cameras,welding,simulation}
mkdir -p src
mkdir -p robot_drivers
mkdir -p simulation/{isaac_sim,gazebo}
mkdir -p tests/{integration,system,benchmarks,fixtures}
mkdir -p scripts/{setup,tools,data}
mkdir -p datasets/{pointclouds,trajectories,calibration}
mkdir -p models

# 3. Create essential files
touch .gitignore
touch .gitattributes
touch .pre-commit-config.yaml
touch README.md
touch CONTRIBUTING.md
touch LICENSE
touch CHANGELOG.md
touch VERSION

# 4. Initialize Git LFS
git lfs install
git lfs track "*.usd"
git lfs track "*.stl"
git lfs track "*.ply"
git lfs track "*.pth"
git lfs track "*.bag"

# 5. First commit
git add .
git commit -m "chore: initial repository structure"

# 6. Create develop branch
git checkout -b develop

# 7. Add remote
git remote add origin https://github.com/yourorg/welding-automation.git
git push -u origin main
git push -u origin develop
```

