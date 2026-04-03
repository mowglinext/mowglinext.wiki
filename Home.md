# MowgliNext Wiki

Welcome to the MowgliNext documentation wiki — the reference hub for the open-source ROS2 autonomous robot mower.

## Quick Links

| Resource | Description |
|----------|-------------|
| [Getting Started](Getting-Started) | First-time setup and deployment |
| [Architecture](Architecture) | System design, packages, data flow |
| [Configuration](Configuration) | All YAML parameters explained |
| [Deployment](Deployment) | Docker Compose setup and troubleshooting |
| [Sensors](Sensors) | GPS and LiDAR driver setup |
| [Firmware](Firmware) | STM32 integration and COBS protocol |
| [Simulation](Simulation) | Gazebo Harmonic testing guide |
| [Behavior Trees](Behavior-Trees) | BT nodes, tree structure, control flow |
| [Contributing](Contributing) | How to contribute to MowgliNext |
| [FAQ](FAQ) | Frequently asked questions |

## Project Links

- **Website:** https://cedbossneo.github.io/mowglinext/
- **GitHub:** https://github.com/cedbossneo/mowglinext
- **Issues:** https://github.com/cedbossneo/mowglinext/issues
- **Discussions:** https://github.com/cedbossneo/mowglinext/discussions

## Monorepo Structure

```
mowglinext/
├── ros2/        ROS2 stack (Nav2, SLAM, BT, coverage planner)
├── docker/      Docker Compose deployment and config
├── sensors/     Dockerized sensor drivers (GPS, LiDAR)
├── gui/         React + Go web interface
├── firmware/    STM32 firmware (motor, IMU, blade)
└── docs/        Landing page (GitHub Pages)
```

## Key Design Decisions

1. **base_link at rear wheel axis** — OpenMower convention
2. **SLAM is sole TF authority** — EKF publishes odometry only
3. **Cyclone DDS** — replaces FastRTPS (stale shm on ARM)
4. **Map frame = GPS frame** — X=east, Y=north, no rotation
5. **Firmware is blade safety authority** — ROS2 is fire-and-forget
6. **Collision monitor for avoidance** — costmap obstacles disabled in planner
