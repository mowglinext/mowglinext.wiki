# Deployment

Docker Compose deployment for MowgliNext. See the full deployment guide in [`docker/README.md`](https://github.com/cedbossneo/mowglinext/blob/main/docker/README.md).

## Deployment Modes

### Standard (All-in-One)

All services on one board:

```bash
cd docker
docker compose up -d
```

Services: `mowgli` (ROS2), `gps`, `lidar`, `gui`, `mosquitto`, `watchtower`

### Remote Split

Hardware on Pi, Nav2 on a powerful remote host:

**Pi (hardware only):**
```bash
docker compose -f docker-compose.remote.pi.yaml up -d
```

**Remote host (Nav2 + GUI):**
```bash
docker compose -f docker-compose.remote.host.yaml up -d
```

### Ser2net (Serial over TCP)

Forward serial devices over the network:

```bash
docker compose -f docker-compose.ser2net.yaml up -d
```

## Container Architecture

| Container | Image | Purpose |
|-----------|-------|---------|
| `mowgli` | `mowgli-ros2` | Full ROS2 stack |
| `mowgli-gps` | `sensors/gps` | u-blox driver + NTRIP |
| `mowgli-lidar` | `sensors/lidar` | LD19 LiDAR driver |
| `gui` | `openmower-gui` | Web interface |
| `mosquitto` | `eclipse-mosquitto` | MQTT broker |
| `watchtower` | `containrrr/watchtower` | Auto-updates |

## DDS Configuration

All ROS2 containers use **Cyclone DDS** with shared config:

```xml
<!-- docker/config/cyclonedds.xml -->
<CycloneDDS>
  <Domain>
    <General>
      <Interfaces>
        <NetworkInterface name="lo" />
      </Interfaces>
    </General>
    <Discovery>
      <MaxAutoParticipantIndex>120</MaxAutoParticipantIndex>
    </Discovery>
  </Domain>
</CycloneDDS>
```

## Updating

Images auto-update via Watchtower, or manually:

```bash
docker compose pull
docker compose up -d
```

## Troubleshooting

See the [full troubleshooting section](https://github.com/cedbossneo/mowglinext/blob/main/docker/README.md#troubleshooting) in the Docker README.

Common issues:
- **DDS discovery fails** — check `ROS_DOMAIN_ID` matches across containers
- **GPS no fix** — verify NTRIP credentials and serial device
- **LiDAR no /scan** — check UART baud rate and device path
- **Nav2 timeout** — increase startup delay for ARM boards
