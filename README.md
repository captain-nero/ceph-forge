<div align="center">

# ⚒️ Ceph Forge

**A containerized Ceph development and distributed storage testing lab**

![Ceph](https://img.shields.io/badge/Ceph-Distributed%20Storage-EF5C55?style=flat-square&logo=ceph&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-Containers-892CA0?style=flat-square&logo=podman&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-Testing-3776AB?style=flat-square&logo=python&logoColor=white)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square)](LICENSE)

[Quick start](#quick-start) · [Architecture](#architecture) · [Configuration](#environment-variables) · [Testing](#cicd-and-testing) · [Roadmap](#development-roadmap)

</div>

---

## Overview

Ceph Forge provides a single-container environment for exploring real Ceph daemons, storage APIs, replication and recovery. It uses the official Ceph base image and Supervisord to coordinate startup and process management.

This lab is maintained under [Captain Nera](https://github.com/captain-nero) and adapted from [benemon/ceph-aio](https://github.com/benemon/ceph-aio), originally developed by Benjamin Holmes and contributors. Features below describe the inherited implementation unless otherwise noted.

| Storage interface | Development use case |
| --- | --- |
| RADOS | Native object storage and pool operations |
| RGW | S3-compatible object storage and Swift |
| RBD | Block image lifecycle and replication |
| CephFS | Distributed filesystem experiments |
| Dashboard | Cluster health and daemon inspection |

> [!IMPORTANT]
> This is a local development and testing lab, not a production or highly available Ceph deployment. Builds and tests for this repository have not been independently verified.

## Contents

- [Container Images](#container-images)
- [Features](#features)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [Services](#services)
- [Accessing Services](#accessing-services)
- [Process Management with Supervisord](#process-management-with-supervisord)
- [Persistent Data](#persistent-data)
- [OpenShift / arbitrary UID](#openshift--arbitrary-uid)
- [Common Operations](#common-operations)
- [Architecture](#architecture)
- [Advantages of This Approach](#advantages-of-this-approach)
- [Differences from Production](#differences-from-production)
- [Troubleshooting](#troubleshooting)
- [Development Workflow](#development-workflow)
- [Nomad Deployment](#nomad-deployment)
- [Extending the Setup](#extending-the-setup)
- [Version Information](#version-information)
- [CI/CD and Testing](#cicd-and-testing)
- [Development Roadmap](#development-roadmap)
- [License and Attribution](#license-and-attribution)
- [References](#references)

---

## Container Images

Build the image locally using Podman or Docker and tag it `ceph-forge:latest`. The base image is `quay.io/ceph/ceph`. The upstream build design supports `linux/amd64` and `linux/arm64`; builds for this repository have not been independently verified. No Ceph Forge registry publication is assumed.

## Features

- **Single Container**: Entire Ceph cluster runs in one container
- **Supervisor Managed**: Process supervision with automatic restarts
- **Full Stack**: MON, MGR, OSD, Dashboard, and RGW (S3/Swift)
- **Development-Ready**: Fast startup with pre-installed Ceph binaries, optimised for dev work
- **Flexible OSDs**: Configurable OSD count with intelligent replication scaling (defaults to 1)
- **Production-like**: Uses real Ceph daemons and standard configuration
- **Modular Scripts**: All setup logic extracted to maintainable, debuggable scripts

## Quick Start

Use this lab on a trusted local machine only. The example credentials are intentionally insecure; do not expose the services publicly. The commands below assume a Linux container runtime (for Windows, use an appropriate Linux VM or WSL2 environment).

### TL;DR

```bash
# Build
cd ceph-forge
podman build -t ceph-forge:latest -f Containerfile .

# Run
podman run -d --name ceph-dev \
  -p 127.0.0.1:3300:3300 -p 127.0.0.1:6789:6789 -p 127.0.0.1:8000:8000 -p 127.0.0.1:8443:8443 \
  ceph-forge:latest

# Check status (wait approximately 60 seconds after start)
podman exec ceph-dev ceph -s

# With multiple OSDs for replication testing
podman run -d --name ceph-dev -e OSD_COUNT=3 \
  -p 127.0.0.1:3300:3300 -p 127.0.0.1:6789:6789 -p 127.0.0.1:8000:8000 -p 127.0.0.1:8443:8443 \
  ceph-forge:latest

# Access dashboard at https://localhost:8443
# Username: admin, Password: admin@ceph123
```

### Build the Image

```bash
cd ceph-forge
podman build -t ceph-forge:latest -f Containerfile .
```

Or with Docker:

```bash
docker build -t ceph-forge:latest -f Containerfile .
```

### Run the Container

Basic usage:

```bash
podman run -d \
  --name ceph-dev \
  -p 127.0.0.1:3300:3300 \
  -p 127.0.0.1:6789:6789 \
  -p 127.0.0.1:8000:8000 \
  -p 127.0.0.1:8443:8443 \
  ceph-forge:latest
```

With custom OSD size:

```bash
podman run -d \
  --name ceph-dev \
  -e OSD_SIZE=50G \
  -p 127.0.0.1:3300:3300 \
  -p 127.0.0.1:6789:6789 \
  -p 127.0.0.1:8000:8000 \
  -p 127.0.0.1:8443:8443 \
  ceph-forge:latest
```

With multiple OSDs (enables replication):

```bash
podman run -d \
  --name ceph-dev \
  -e OSD_COUNT=3 \
  -p 127.0.0.1:3300:3300 \
  -p 127.0.0.1:6789:6789 \
  -p 127.0.0.1:8000:8000 \
  -p 127.0.0.1:8443:8443 \
  ceph-forge:latest
```

With custom dashboard credentials:

```bash
podman run -d \
  --name ceph-dev \
  -e DASHBOARD_USER=myadmin \
  -e DASHBOARD_PASS=CHANGE_ME_LOCAL_PASSWORD \
  -p 127.0.0.1:3300:3300 \
  -p 127.0.0.1:6789:6789 \
  -p 127.0.0.1:8000:8000 \
  -p 127.0.0.1:8443:8443 \
  ceph-forge:latest
```

**Note**: The default configuration uses a single 10GB OSD, which is optimal for development and uses minimal resources. Multiple OSDs can be configured to test replication behaviour.

### Check Startup Progress

```bash
podman logs -f ceph-dev
```

Wait for "Bootstrap complete!" message, then check cluster status:

```bash
podman exec ceph-dev ceph -s
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MON_IP` | 0.0.0.0 | Monitor address. `0.0.0.0` auto-detects the default route's source address; set explicitly if detection picks the wrong interface |
| `OSD_COUNT` | 1 | Number of OSD daemons to create (1-N supported, intelligently scales replication) |
| `OSD_SIZE` | 10G | Size of each OSD (supports K, M, G, T suffixes) |
| `CEPH_PUBLIC_NETWORK` | 0.0.0.0/0 | Public network CIDR for client-facing traffic |
| `CEPH_CLUSTER_NETWORK` | 0.0.0.0/0 | Cluster network CIDR for internal OSD traffic |
| `CEPH_FSID` | auto-generated | Cluster FSID (UUID) |
| `DASHBOARD_USER` | admin | Dashboard login username |
| `DASHBOARD_PASS` | admin@ceph123 | Dashboard login password |
| `DISABLE_MON_DISK_WARNINGS` | false | Set to `true` to disable monitor disk space warnings (useful for CI/testing) |
| `ENABLE_RGW` | true | Set to `false` to skip the RADOS Gateway (realm/zone setup, daemon, S3 API) |
| `ENABLE_DASHBOARD` | true | Set to `false` to skip the mgr dashboard module and its setup |
| `ENABLE_RBD` | true | Set to `false` to skip creation of the `rbd` pool |
| `ENABLE_CEPHFS` | true | Set to `false` to skip the MDS and `cephfs` filesystem (pools `cephfs_metadata`/`cephfs_data`) |

Every subsystem is on by default; the `ENABLE_` flags exist to trim the
cluster to what a use case needs (e.g. RBD-only for Ceph-CSI work). Flags
control per-boot process wiring only — on persistent volumes, disabling a
subsystem leaves its pools dormant and re-enabling reattaches to them.

### Intelligent Replication Scaling

The container automatically configures replication based on `OSD_COUNT`:

| OSD Count | Pool Size | Min Size | Behaviour |
|-----------|-----------|----------|-----------|
| 1 | 1 | 1 | No replication, redundancy warnings silenced |
| 2 | 2 | 1 | 2x replication, can tolerate one OSD down in this lab, subject to placement and cluster health |
| 3+ | 3 | 2 | 3x replication (Ceph best practice), requires 2 OSDs minimum |

This scaling happens automatically - no manual configuration required.

## Services

This container runs the following services via supervisord:

- **ceph-mon**: Monitor daemon (cluster coordination)
- **ceph-mgr**: Manager daemon (metrics, orchestration)
- **ceph-osd-0**: OSD daemon (10GB data storage by default)
- **ceph-rgw**: RADOS Gateway (S3/Swift API) (unless `ENABLE_RGW=false`)
- **auth-setup**: One-shot configuration of cephx authentication (ensures proper client authentication)
- **dashboard-setup**: One-shot setup for Ceph dashboard (unless `ENABLE_DASHBOARD=false`)
- **rbd-pool-setup**: One-shot creation of RBD block pool for testing (unless `ENABLE_RBD=false`)
- **rgw-setup**: One-shot creation of RGW realm/zonegroup/zone configuration (unless `ENABLE_RGW=false`)
- **ceph-mds** / **mds-setup**: Metadata server and CephFS filesystem creation (unless `ENABLE_CEPHFS=false`)

Setup one-shots run with `autorestart=unexpected`, so a transient failure
retries rather than leaving the container half-configured. Each writes a
completion marker under `/ceph-run/`.

### Readiness

The image defines a Docker `HEALTHCHECK` that reports healthy once every
enabled subsystem's setup one-shot has completed, the monitor responds,
and (when CephFS is enabled) the MDS is active — including after a
restart, where the setup markers persist but the MDS must rejoin.
To wait for a fully configured cluster:

```bash
until [ "$(docker inspect --format '{{.State.Health.Status}}' ceph-dev)" = "healthy" ]; do
  sleep 5
done
```

## Accessing Services

### Ceph Dashboard

- **URL**: https://localhost:8443
- **Default Username**: `admin` (configurable via `DASHBOARD_USER`)
- **Default Password**: `admin@ceph123` (configurable via `DASHBOARD_PASS`)
- **Note**: Self-signed certificate - you will need to accept the security warning in your browser

### RBD (RADOS Block Device)

The cluster includes a pre-configured `rbd` pool for block device testing:

```bash
# Create a 1GB block device image
podman exec ceph-dev rbd create testimage --size 1024 --pool rbd

# List images
podman exec ceph-dev rbd ls rbd

# Get image info
podman exec ceph-dev rbd info rbd/testimage

# Remove image
podman exec ceph-dev rbd rm rbd/testimage
```

### RADOS Gateway (S3/Swift)

- **Endpoint**: http://127.0.0.1:8000

Use the IP literal rather than `localhost`: RGW applies virtual-host
bucket parsing to hostnames that do not match its configured DNS name,
so S3 requests via `localhost` fail with `NoSuchBucket`. IP endpoints
are always treated as path-style.
- **Realm**: default
- **Zone**: default
- **Zonegroup**: default

**Create a user**:
```bash
podman exec ceph-dev radosgw-admin user create \
  --uid=testuser \
  --display-name="Test User" \
  --access-key=test \
  --secret-key=test
```

### S3 API Example

Using AWS CLI:
```bash
aws --endpoint-url http://127.0.0.1:8000 \
    s3 mb s3://testbucket

aws --endpoint-url http://127.0.0.1:8000 \
    s3 cp /etc/hosts s3://testbucket/test.txt

aws --endpoint-url http://127.0.0.1:8000 \
    s3 ls s3://testbucket/
```

Or using environment variables:
```bash
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
export AWS_ENDPOINT_URL=http://127.0.0.1:8000

aws s3 mb s3://mybucket
aws s3 ls
```

### Ceph CLI

From inside the container:
```bash
podman exec -it ceph-dev bash
ceph -s                    # Cluster status
ceph osd tree              # OSD topology
ceph health detail         # Detailed health info
rados df                   # Pool usage
```

From the host (if you mount the config):
```bash
podman run -d \
  --name ceph-dev \
  -v ./ceph-conf:/etc/ceph:z \
  -p 127.0.0.1:3300:3300 \
  -p 127.0.0.1:6789:6789 \
  -p 127.0.0.1:8000:8000 \
  -p 127.0.0.1:8443:8443 \
  ceph-forge:latest

# Then from host:
ceph -c ./ceph-conf/ceph.conf -s
```

## Process Management with Supervisord

All daemons are managed by supervisord, which provides:

- **Automatic restart** if a daemon crashes
- **Proper startup ordering** via priority settings
- **Individual log files** for each daemon
- **Process monitoring** and status reporting

### Check Process Status

```bash
podman exec ceph-dev supervisorctl status
```

Output will show something like:
```
ceph-mgr                         RUNNING   pid 62, uptime 0:01:26
ceph-mon                         RUNNING   pid 60, uptime 0:01:26
ceph-osd-0                       RUNNING   pid 63, uptime 0:01:26
ceph-rgw                         RUNNING   pid 2618, uptime 0:00:34
dashboard-setup                  EXITED    Oct 15 10:48 AM
mgr-bootstrap                    EXITED    Oct 15 10:48 AM
rbd-pool-setup                   EXITED    Oct 15 10:49 AM
rgw-setup                        EXITED    Oct 15 10:50 AM
```

### Restart a Specific Daemon

```bash
podman exec ceph-dev supervisorctl restart ceph-mgr
```

### View Daemon Logs

```bash
# Via supervisor logs
podman exec ceph-dev tail -f /ceph-run/supervisor/ceph-mon.log
podman exec ceph-dev tail -f /ceph-run/supervisor/ceph-osd-0.log

# Or via podman logs (shows all output)
podman logs -f ceph-dev
```

## Persistent Data

To persist cluster data beyond the container's lifetime, mount volumes
for the data and config directories:

```bash
podman run -d \
  --name ceph-dev \
  -v ceph-data:/var/lib/ceph:z \
  -v ceph-config:/etc/ceph:z \
  -p 127.0.0.1:3300:3300 \
  -p 127.0.0.1:6789:6789 \
  -p 127.0.0.1:8000:8000 \
  -p 127.0.0.1:8443:8443 \
  ceph-forge:latest
```

The bootstrap script is idempotent and recreation-safe: the monitor
identity is recorded on the config volume at first bootstrap, and on
every boot the container regenerates its runtime wiring around the
existing data - OSD supervisor programs, ceph.conf, and the monitor's
advertised address (the monmap is rewritten if the container IP
changed). The same volumes can therefore be mounted into a brand-new
container (after `podman rm`, or a compose recreation) and the cluster
returns with its data intact. Run the new container with the same
OSD_COUNT the volumes were created with.

## OpenShift / arbitrary UID

The image runs unchanged as root (the default above) **and** as an
arbitrary non-root UID with GID 0, so it is accepted by OpenShift's
`restricted-v2` SCC with no `securityContext`, added capabilities, or
privileged mode. Deploy it with a PVC at `/var/lib/ceph`; OpenShift's
`fsGroup` makes the volume writable to the assigned UID. When running as
root, daemons still drop to the `ceph` user exactly as before.

Two things to know:

- **Runtime paths moved.** Supervisor sockets/logs, the Ceph run
  directory, and setup markers now live under `/ceph-run` (previously
  `/var/run/ceph` and `/var/log/supervisor`) so an arbitrary UID can write
  them and no data-volume mount can shadow them. Daemon logs are at
  `/ceph-run/supervisor/*.log`. This affects root-mode users whose tooling
  referenced the old paths.
- **Volumes are not portable across UID modes.** Data written as root is
  owned by the `ceph` user (UID 167); a volume created that way cannot be
  reused by an arbitrary OpenShift UID, and vice versa. Pick one mode per
  set of volumes.

## Common Operations

### Create a Pool

```bash
podman exec ceph-dev ceph osd pool create mypool 32
```

### Store an Object via RADOS

```bash
podman exec ceph-dev rados -p mypool put testobj /etc/hosts
podman exec ceph-dev rados -p mypool ls
podman exec ceph-dev rados -p mypool get testobj /tmp/retrieved
```

### Store an Object via S3

```bash
# Create RGW user first
podman exec ceph-dev radosgw-admin user create \
  --uid=testuser --display-name="Test" \
  --access-key=test --secret-key=test

# Use aws CLI
aws --endpoint-url http://127.0.0.1:8000 \
  s3 cp /etc/hosts s3://testbucket/myfile
```

### Check OSD Status

```bash
podman exec ceph-dev ceph osd stat
podman exec ceph-dev ceph osd tree
podman exec ceph-dev ceph osd df
```

### View Health Details

```bash
podman exec ceph-dev ceph health detail
```

### Test Replication (Multiple OSDs)

With multiple OSDs, you can verify replication is working:

```bash
# Start cluster with 3 OSDs
podman run -d --name ceph-dev -e OSD_COUNT=3 -p 127.0.0.1:3300:3300 -p 127.0.0.1:6789:6789 -p 127.0.0.1:8000:8000 -p 127.0.0.1:8443:8443 ceph-forge:latest

# Wait for the container to report healthy
until [ "$(podman inspect --format '{{.State.Health.Status}}' ceph-dev)" = "healthy" ]; do
  sleep 5
done

# Verify all OSDs are up
podman exec ceph-dev ceph osd tree

# Check pool replication settings
podman exec ceph-dev ceph osd pool get rbd size
podman exec ceph-dev ceph osd pool get rbd min_size

# Write test object
echo "test data" | podman exec -i ceph-dev rados put testobj - -p rbd

# Inspect object placement (acting OSD set)
podman exec ceph-dev ceph osd map rbd testobj

# List objects in the pool
podman exec ceph-dev rados -p rbd ls
```

## Architecture

```mermaid
flowchart TD
    A[Container entrypoint] --> B[Bootstrap and runtime configuration]
    B --> C[Supervisord]
    C --> MON[MON]
    C --> MGR[MGR and dashboard]
    C --> OSD[OSD daemons]
    C --> RGW[RGW - S3 and Swift]
    C --> MDS[MDS - CephFS]
    OSD --> RADOS[(RADOS pools)]
    RGW --> RADOS
    MDS --> RADOS
    RBD[RBD clients] --> RADOS
    MON --> H[Readiness checks]
    MDS --> H
    B --> H
```

*Conceptual overview; the detailed startup sequence follows below.*

This container uses a **supervisor-based architecture** with **modular setup scripts**:

```
entrypoint.sh
    ↓
bootstrap.sh
    ↓ every boot: regenerates ceph.conf plus OSD and per-subsystem
    ↓   supervisor config in /etc/supervisord.d/ (from OSD_COUNT and
    ↓   the ENABLE_ flags), refreshes the monmap if the container IP
    ↓   changed
    ↓ first boot only: creates FSID, keyrings, monmap, records the
    ↓   node identity, prepares OSD directories
    ↓
supervisord (process manager)
    ↓
    ├── run-mon.sh (priority 10) - Monitor daemon wrapper
    ├── setup-mgr.sh (priority 15, one-shot) - Configures MGR
    ├── run-mgr.sh (priority 20) - Manager daemon wrapper
    ├── setup-osd.sh (priority 30+N, per-OSD) - Initialises OSDs
    ├── setup-auth.sh (priority 95, one-shot) - Configures cephx authentication
    ├── setup-dashboard.sh (priority 100, one-shot) - Configures dashboard (ENABLE_DASHBOARD)
    ├── setup-rbd.sh (priority 105, one-shot) - Creates RBD pool (ENABLE_RBD)
    ├── setup-rgw.sh (priority 110, one-shot) - Configures RGW realm/zone (ENABLE_RGW)
    ├── setup-mds.sh (priority 115, one-shot) - Creates CephFS (ENABLE_CEPHFS)
    ├── ceph-mds via run-mds.sh (priority 118) - MDS daemon wrapper (ENABLE_CEPHFS)
    └── run-rgw.sh (priority 120) - RGW daemon wrapper (ENABLE_RGW)

healthcheck.sh (Docker HEALTHCHECK)
    → healthy once every enabled subsystem's setup one-shot has
      written its completion marker and the monitor responds
```

### Setup Scripts

All setup logic has been extracted to maintainable scripts in `/scripts/`:

- **run-mon.sh**: Starts monitor daemon with logging
- **run-mgr.sh**: Waits for keyring, then starts manager daemon
- **run-rgw.sh**: Waits for the RGW configuration marker, then starts the RGW daemon (never before the realm exists)
- **run-mds.sh**: Waits for the CephFS configuration marker, then starts the MDS daemon
- **setup-mgr.sh**: Creates manager keyring, sets PG limits, disables autoscaler, configures security and dev-container warning suppressions
- **setup-auth.sh**: Configures cephx authentication for secure client connections
- **setup-dashboard.sh**: Waits for an active mgr, enables dashboard, creates user, configures SSL
- **setup-rbd.sh**: Waits for OSDs, creates and initialises the RBD pool
- **setup-rgw.sh**: Waits for OSDs, creates RGW realm/zonegroup/zone and commits the period
- **setup-mds.sh**: Creates CephFS pools, the filesystem and the MDS keyring
- **setup-osd.sh**: Serialises OSD creation, initialises with BlueStore, starts daemon
- **healthcheck.sh**: Docker HEALTHCHECK - healthy once all setup markers exist, the mon responds, and the MDS is active (when CephFS is enabled)
- **lib/common.sh**: Shared utilities (logging, condition waits, idempotency, node identity)
- **lib/config.sh**: Pure configuration helpers (replication sizing, version matrix) - unit-tested in `tests/unit/`

All setup one-shots are **idempotent** (marker files in `/ceph-run/`)
and run with `autorestart=unexpected`, so a transient failure retries
rather than leaving the container half-configured.

### Key Design Decisions

1. **Supervisord**: Manages all daemons with automatic restarts
2. **Modular Scripts**: All logic extracted to separate, testable scripts
3. **Per-boot vs one-time bootstrap**: runtime wiring (ceph.conf, supervisor includes, monmap address) regenerates every boot so recreated containers work over persistent volumes; cluster identity is created once
4. **Condition-gated startup**: scripts wait on actual prerequisites (mon responsive, OSDs up, setup markers) - no timing sleeps
5. **Retryable one-shots**: setup programs are idempotent and restart on unexpected exit
6. **Daemons start after their configuration exists**: RGW and MDS wrappers gate on setup completion markers, never racing their own setup
7. **Dynamic subsystem config**: supervisor programs generated per boot from OSD_COUNT and the ENABLE_ flags
8. **Serialised OSD Creation**: OSDs initialise sequentially to prevent race conditions
9. **Intelligent Replication**: Pool size scales automatically with OSD count
10. **Explicit readiness**: the HEALTHCHECK is the container's readiness contract - consumers gate on it instead of polling ceph

## Advantages of This Approach

Compared to manual script-based daemon management:

- **Robust**: Automatic restart on daemon failure
- **Observable**: Easy to check status and logs per daemon
- **Maintainable**: Clear separation of bootstrap vs runtime, modular scripts
- **Debuggable**: Each script can be tested independently with clear error messages
- **Production-like**: Uses real daemon commands
- **Simple**: Short entrypoint, clean supervisor config, all complexity in scripts
- **Idempotent**: Can restart container without re-bootstrapping
- **Consistent**: Uniform logging and error handling across all components

## Differences from Production

> [!WARNING]
> Development only. Do not use this configuration to store production data.

Key differences from production:

- Single node (no fault tolerance at node level)
- File-backed OSDs (not real block devices)
- Self-signed certificates
- All services on one host
- No high availability
- Simplified authentication
- All daemons share the same hostname
- Default single OSD configuration (replication can be enabled via `OSD_COUNT`)

**Default single OSD**: For development and testing application code, a single OSD provides all necessary functionality (object storage, S3 API, RGW) with faster startup and lower resource usage. Multiple OSDs can be configured to test replication and failure scenarios.

## Troubleshooting

### Container Will Not Start

Check the logs:
```bash
podman logs ceph-dev
```

Look for bootstrap errors or supervisor startup issues.

### Daemon Keeps Restarting

Check supervisor status:
```bash
podman exec ceph-dev supervisorctl status
```

Check specific daemon logs:
```bash
podman exec ceph-dev tail -100 /ceph-run/supervisor/ceph-osd-0-error.log
```

### Dashboard Not Accessible

1. Check if dashboard setup completed:
   ```bash
   podman exec ceph-dev supervisorctl status dashboard-setup
   ```

2. Check if dashboard is enabled:
   ```bash
   podman exec ceph-dev ceph mgr module ls | grep dashboard
   ```

3. Check dashboard URL:
   ```bash
   podman exec ceph-dev ceph mgr services
   ```

### RGW Not Working

1. Check RGW daemon status:
   ```bash
   podman exec ceph-dev supervisorctl status ceph-rgw
   ```

2. Check RGW logs:
   ```bash
   podman exec ceph-dev tail -100 /ceph-run/supervisor/ceph-rgw.log
   ```

3. Test connectivity (should return 404 with NoSuchBucket error in XML):
   ```bash
   curl http://127.0.0.1:8000
   ```

4. Check if realm was created:
   ```bash
   podman exec ceph-dev radosgw-admin realm list
   ```

**Note**: RGW in single-OSD setups may require PG autoscaling to be disabled, otherwise realm creation can fail with "Numerical result out of range". This is automatically configured in the bootstrap.

### Health Warnings

The cluster is configured to maintain `HEALTH_OK` status in development:

**Automatically resolved:**
- `AUTH_INSECURE_GLOBAL_ID_RECLAIM_ALLOWED`: Disabled by default (security best practice, CVE-2021-20288)
- `POOL_NO_REDUNDANCY`: Warnings silenced for single-OSD setups (expected behaviour)
- `POOL_APP_NOT_ENABLED`: Silenced - RGW creates pools on demand and tagging timing varies by Ceph version

**Other potential warnings:**
- `TOO_FEW_PGS`: Fine for testing with small pools
- `MGR_MODULE_ERROR`: Check which module and its logs

With multiple OSDs (`OSD_COUNT > 1`), pool redundancy warnings are enabled and replication is configured automatically.

### Reset Everything

**Warning:** Removing the named volumes permanently deletes the stored cluster data and configuration.

Stop and remove the container:
```bash
podman stop ceph-dev
podman rm ceph-dev
```

If using volumes:
```bash
podman volume rm ceph-data ceph-config
```

Start fresh:
```bash
podman run -d --name ceph-dev -p 127.0.0.1:3300:3300 -p 127.0.0.1:6789:6789 -p 127.0.0.1:8000:8000 -p 127.0.0.1:8443:8443 ceph-forge:latest
```

## Development Workflow

### Typical Development Session

1. **Start the cluster**:
   ```bash
   podman run -d --name ceph-dev -p 127.0.0.1:3300:3300 -p 127.0.0.1:6789:6789 -p 127.0.0.1:8000:8000 -p 127.0.0.1:8443:8443 ceph-forge:latest
   ```

2. **Wait for readiness** (typically 30-60 seconds):
   ```bash
   until [ "$(podman inspect --format '{{.State.Health.Status}}' ceph-dev)" = "healthy" ]; do
     sleep 5
   done
   # Or watch the boot: podman logs -f ceph-dev
   ```

3. **Check cluster health**:
   ```bash
   podman exec ceph-dev ceph -s
   ```

4. **Access dashboard**: Open https://localhost:8443 (admin/admin@ceph123)

5. **Test S3 API**: Create user and test with aws CLI

6. **Stop when done**:
   ```bash
   podman stop ceph-dev
   podman rm ceph-dev
   ```

### Testing Replication Scenarios

For testing replication, recovery, or failure scenarios:

1. **Start with multiple OSDs**:
   ```bash
   podman run -d --name ceph-dev -e OSD_COUNT=3 -p 127.0.0.1:3300:3300 -p 127.0.0.1:6789:6789 -p 127.0.0.1:8000:8000 -p 127.0.0.1:8443:8443 ceph-forge:latest
   ```

2. **Verify replication**:
   ```bash
   podman exec ceph-dev ceph osd pool get rbd size  # Should show: size: 3
   ```

3. **Test with replicated data** and observe behaviour with multiple copies

## Nomad Deployment

For production-like deployments using HashiCorp Nomad, see the [nomad/README.md](nomad/README.md) for detailed deployment instructions and Ceph-CSI integration.

## Extending the Setup

### CephFS

CephFS ships built in and on by default — every container runs an MDS
and creates a `cephfs` filesystem (set `ENABLE_CEPHFS=false` to skip it):

```bash
# Verify the filesystem and MDS
podman exec ceph-dev ceph fs ls
podman exec ceph-dev ceph mds stat
```

Clients on the container's network can use the filesystem through
`ceph-fuse`, the kernel client, or the `libcephfs` bindings (the
`python3-cephfs` module ships in the image).

### Custom Configuration

`/etc/ceph/ceph.conf` is regenerated on every boot (this is how the
container keeps its advertised address correct across recreation), so
mounting a custom ceph.conf over it does not work. Apply custom
settings through the cluster's configuration database instead, which
persists in the monitor store:

```bash
podman exec ceph-dev ceph config set osd osd_memory_target 1073741824
podman exec ceph-dev ceph config dump
```

## Version Information

- Base image: `quay.io/ceph/ceph` (version specified via `CEPH_VERSION` ARG in Containerfile)
- Supervisor and jq: installed from EPEL/CentOS Stream repos at build time

To use a different Ceph version, update the `CEPH_VERSION` ARG in the Containerfile.

## CI/CD and Testing

The inherited GitHub Actions workflow is designed to discover stable Ceph releases using `skopeo`, run pytest/Testcontainers integration tests on pushes and pull requests, and run extended recovery, persistence, network RBD and S3 tests on a weekly schedule. It also includes a Quay.io publishing stage.

Before enabling publishing, review the workflow configuration, replace upstream registry destinations with an authorized registry namespace, and configure repository-specific credentials. See [CI-CD-SETUP.md](CI-CD-SETUP.md). Build, test and publishing status for Ceph Forge has not yet been verified.

## Development Roadmap

Planned extensions (not implemented or validated by this README):

- [ ] RGW/S3 compatibility and regression scenarios.
- [ ] RADOS and RBD latency measurements with reproducible workloads.
- [ ] Automated daemon recovery and persistence experiments.

## License and Attribution

Apache-2.0. Preserve the upstream LICENSE, any applicable NOTICE file, copyright notices and original Git authorship. See [upstream Ceph AIO](https://github.com/benemon/ceph-aio) for the original implementation. This README is adapted for Ceph Forge; it does not claim authorship of inherited code or upstream commits.

## References

- [Ceph Documentation](https://docs.ceph.com/)
- [Ceph Manual Deployment](https://docs.ceph.com/en/latest/install/manual-deployment/)
- [RADOS Gateway Documentation](https://docs.ceph.com/en/latest/radosgw/)
- [Ceph Dashboard Documentation](https://docs.ceph.com/en/latest/mgr/dashboard/)
- [Supervisor Documentation](http://supervisord.org/)
