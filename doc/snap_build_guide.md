# CBenchSuite Snap Package - Complete Guide

## Prerequisites

### On Ubuntu Desktop/Server:
```bash
sudo apt update
sudo apt install snapcraft lxd
sudo snap install snapcraft --classic

# Initialize LXD for clean builds
sudo lxd init --auto
```

### On Ubuntu Core:
No build tools needed - just install the pre-built snap.

---

## Building the Snap

### 1. Prepare Your Project

Navigate to your cbenchsuite directory:
```bash
cd cbenchsuite
```

### 2. Optional: Create the Snap Directory Structure

```bash
# Create snap directory
mkdir -p snap

# Create snapcraft.yaml (use the provided YAML configuration)
cat > snap/snapcraft.yaml << 'EOF'
# Paste the complete snapcraft.yaml content here
EOF
```

### 3. Build the Snap

**Option A: Build in LXD container (Recommended - Clean Build)**
```bash
snapcraft --use-lxd
```

**Option B: Build in current environment (Faster but may have dependency issues)**
```bash
snapcraft
```

**Option C: Build for specific architecture**
```bash
# For ARM64
snapcraft --use-lxd --target-arch=arm64

# For AMD64
snapcraft --use-lxd --target-arch=amd64
```

### 4. Build Output

After successful build, you'll get:
```
cbenchsuite_1.0_amd64.snap
```

The version and architecture may vary based on your configuration.

---

## Installation

### On Ubuntu Desktop/Server

#### Local Installation (Development/Testing)
```bash
# Install the snap (dangerous flag required for local snaps)
sudo snap install cbenchsuite_*.snap --dangerous

# For development with more permissive access
sudo snap install cbenchsuite_*.snap --dangerous --devmode
```

#### Connect Required Interfaces
```bash
# Connect system observation interfaces
sudo snap connect cbenchsuite:system-observe
sudo snap connect cbenchsuite:hardware-observe
sudo snap connect cbenchsuite:process-control
sudo snap connect cbenchsuite:mount-observe
sudo snap connect cbenchsuite:kernel-module-observe
sudo snap connect cbenchsuite:log-observe

# Connect data persistence
sudo snap connect cbenchsuite:dot-local-share-cbench
```

#### Auto-connect Script (Recommended)
```bash
# Create and run auto-connect script
cat > connect-cbench.sh << 'EOF'
#!/bin/bash
echo "Connecting CBenchSuite interfaces..."
sudo snap connect cbenchsuite:system-observe
sudo snap connect cbenchsuite:hardware-observe
sudo snap connect cbenchsuite:process-control
sudo snap connect cbenchsuite:mount-observe
sudo snap connect cbenchsuite:kernel-module-observe
sudo snap connect cbenchsuite:log-observe
sudo snap connect cbenchsuite:dot-local-share-cbench
echo "All interfaces connected successfully!"
EOF

chmod +x connect-cbench.sh
./connect-cbench.sh
```

### On Ubuntu Core

#### Transfer and Install
```bash
# On your build machine, transfer the snap
scp cbenchsuite_*.snap user@ubuntu-core-device:~/

# SSH into Ubuntu Core device
ssh user@ubuntu-core-device

# Install the snap
sudo snap install cbenchsuite_*.snap --dangerous

# Run the auto-connect script (same as above)
```

---

## Configuration

### Auto-Configuration (Recommended)

CBenchSuite stores its database and results automatically in:
```
$HOME/.local/share/cbenchsuite/
```

**Initial Setup:**
```bash
# The snap auto-creates necessary directories on first run
cbenchsuite -l

# Verify installation
cbenchsuite -l -v
```

### Database Location

Default database location:
```
$HOME/.local/share/cbenchsuite/db/db.sqlite
```

To use a custom database location:
```bash
# Set via environment (for current session)
export CBENCH_DB_PATH="$HOME/my-benchmarks/results.sqlite"
cbenchsuite -p cpusched.yield-bench
```

### Module Configuration

List available modules:
```bash
cbenchsuite -l
```

Expected output:
```
kernel
    compile              Linux kernel compile benchmark
compression
    7zip-bench           p7zip's integrated benchmark
    compr                Generic compression benchmark
cpusched
    yield-bench          CPU scheduler stress test
linux_perf
    hackbench            Process scheduler benchmark
    sched-pipe           Pipe performance benchmark
math
    bench_dhry           Dhrystone benchmark
    bench_whet           Whetstone benchmark
    bench_linpack        Linpack benchmark
cooldown
    cooldown             System cooldown helper
    cooldown_sleep       Sleep-based cooldown
sysctl
    drop-caches          Drop kernel caches
    monitor-meminfo      Monitor memory information
    monitor-stat         Monitor system statistics
```

---

## Usage Examples

### Basic Benchmark Execution

**Single benchmark:**
```bash
cbenchsuite -p cpusched.yield-bench
```

**Multiple benchmarks (sequential):**
```bash
cbenchsuite -p cpusched.yield-bench math.bench_dhry
```

**Parallel execution:**
```bash
cbenchsuite -p "cpusched.yield-bench;cooldown.sleep"
```

**With options:**
```bash
cbenchsuite -p "linux_perf.hackbench:groups=10:pipe=1"
```

**With system info (recommended):**
```bash
cbenchsuite -p -i "Ubuntu Core 22, Kernel 5.15" linux_perf.hackbench
```

### Generate Reports

**Quick plot generation:**
```bash
# Using the plotter
cbenchsuite.plotter -d ~/.local/share/cbenchsuite/db/db.sqlite

# In plotter CLI
data  > automagic
```

**Generate statistics:**
```bash
cbenchsuite.statistics ~/.local/share/cbenchsuite/db/db.sqlite
```

**Merge multiple databases:**
```bash
cbenchsuite.db-merge merged.sqlite db1.sqlite db2.sqlite
```

---

## Verification

### Check Installation Status
```bash
# List installed snaps
snap list | grep cbenchsuite

# Check connected interfaces
snap connections cbenchsuite

# Check snap info
snap info cbenchsuite
```

### Test Basic Functionality
```bash
# Test listing modules (should work without root)
cbenchsuite -l

# Test simple benchmark
cbenchsuite --max-runs 3 --min-runtime 10 -p math.bench_dhry

# Check database was created
ls -lh ~/.local/share/cbenchsuite/db/db.sqlite
```

### Permission Test
```bash
# This should show warnings about priority setting (expected without root)
cbenchsuite -p cpusched.yield-bench

# To run with full permissions (root)
sudo cbenchsuite -p cpusched.yield-bench
```

---

## Troubleshooting

### Build Issues

**Problem: Build fails with "cmake not found"**
```bash
# Ensure build packages are installed
snapcraft clean
snapcraft --use-lxd
```

**Problem: LXD not initialized**
```bash
sudo lxd init --auto
```

### Installation Issues

**Problem: Interface connection fails**
```bash
# Check available interfaces
snap interface system-observe

# Manually connect
sudo snap connect cbenchsuite:system-observe :system-observe
```

**Problem: Database permission denied**
```bash
# Ensure directory exists with correct permissions
mkdir -p ~/.local/share/cbenchsuite/db
chmod 755 ~/.local/share/cbenchsuite
```

### Runtime Issues

**Problem: "NOTICE: ... failed to set priority" messages**

This is normal for non-root users. For accurate benchmarks:
```bash
sudo cbenchsuite -p your.benchmark
```

**Problem: Module not found**
```bash
# Check module path
echo $SNAP
ls $SNAP/lib/cbench/modules/

# Reinstall if necessary
sudo snap remove cbenchsuite
sudo snap install cbenchsuite_*.snap --dangerous
```

---

## Ubuntu Core Specific Notes

### Limitations on Ubuntu Core

❌ **Won't work:**
- Kernel compilation benchmarks (no development headers)
- Deep system modifications requiring kernel access

✅ **Will work:**
- Math benchmarks (dhrystone, whetstone, linpack)
- Compression benchmarks (7zip)
- CPU scheduling benchmarks
- Most performance monitoring
- All data collection and plotting features

### Recommended Ubuntu Core Workflow

1. **Run benchmarks on Ubuntu Core:**
```bash
cbenchsuite --max-runs 10 -i "Production Ubuntu Core Device" -p math.bench_dhry
```

2. **Copy database to desktop for analysis:**
```bash
# On Ubuntu Core device
scp ~/.local/share/cbenchsuite/db/db.sqlite user@desktop:~/

# On desktop machine
cbenchsuite.plotter -d ~/db.sqlite
```

3. **Generate reports on desktop** (matplotlib works better on desktop)

---

## Publishing to Snap Store (Optional)

Once tested, you can publish to the Snap Store:

```bash
# Login to Snap Store
snapcraft login

# Register the snap name
snapcraft register cbenchsuite

# Upload the snap
snapcraft upload cbenchsuite_*.snap --release=stable
```

---

## Advanced Configuration

### Custom Build Options

Edit `snap/snapcraft.yaml` to customize:

```yaml
# Add custom CMake parameters
cmake-parameters:
  - -DCMAKE_BUILD_TYPE=Release
  - -DCUSTOM_OPTION=ON
  
# Add more modules
stage-packages:
  - your-additional-package
```

### Environment Variables

Create a wrapper script for custom environment:
```bash
cat > ~/cbench-wrapper.sh << 'EOF'
#!/bin/bash
export CBENCH_DB_PATH="$HOME/benchmarks/results.sqlite"
export CBENCH_MAX_RUNS=20
cbenchsuite "$@"
EOF
chmod +x ~/cbench-wrapper.sh
```

---

## Quick Start Summary

```bash
# 1. Build
cd cbenchsuite
mkdir snap
# Add snapcraft.yaml
snapcraft --use-lxd

# 2. Install
sudo snap install cbenchsuite_*.snap --dangerous

# 3. Connect interfaces (auto-script)
bash connect-cbench.sh

# 4. Run first benchmark
cbenchsuite -l
cbenchsuite -p math.bench_dhry

# 5. Generate plots
cbenchsuite.plotter -d ~/.local/share/cbenchsuite/db/db.sqlite
```

## Support

For issues or questions:
- Check CBenchSuite documentation: [cbenchsuite.org](http://cbenchsuite.org)
- Snap documentation: [snapcraft.io/docs](https://snapcraft.io/docs)
- Ubuntu Core: [ubuntu.com/core/docs](https://ubuntu.com/core/docs)