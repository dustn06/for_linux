# Network Analyzer

A cross-platform C++ network analysis tool with terminal UI.

## Features

| Feature | Description |
|---|---|
| **Network Speed Monitor** | Real-time download/upload speed per interface with live bar charts |
| **IP Address Checker** | DNS resolution, IPv4/IPv6 detection, public/private classification, local interface listing |
| **Ping** | ICMP echo request with RTT statistics (min/avg/max, packet loss) |
| **Traceroute** | Hop-by-hop path tracing with reverse DNS lookup |
| **LAN Scanner** | Multi-threaded host discovery via TCP connect + ICMP, ARP MAC lookup |

## Build

### Windows — Visual Studio

Open `NetworkAnalyzer.sln` in Visual Studio 2019 or 2022, then build with **Ctrl+Shift+B**.

Or via CMake:
```bat
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
.\build\Release\NetworkAnalyzer.exe
```

> **Note:** Ping and Traceroute use raw sockets. Run as **Administrator** on Windows.

---

### Linux — GCC / Clang

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

Run:
```bash
# Option 1: with sudo
sudo ./build/NetworkAnalyzer

# Option 2: grant raw socket capability (no sudo needed afterward)
sudo setcap cap_net_raw+ep ./build/NetworkAnalyzer
./build/NetworkAnalyzer
```

---

## Project Structure

```
NetworkAnalyzer/
├── include/
│   ├── common.h          # Shared types, platform wrappers, checksum, colors
│   ├── network_speed.h   # Speed monitor interface
│   ├── ip_checker.h      # IP/DNS checker interface
│   ├── ping.h            # Ping & Traceroute interface
│   ├── lan_scanner.h     # LAN scanner interface
│   └── ui.h              # Terminal UI interface
├── src/
│   ├── main.cpp          # Entry point
│   ├── common.cpp        # Shared utilities
│   ├── network_speed.cpp # Speed monitor (Windows: GetIfTable2, Linux: /proc/net/dev)
│   ├── ip_checker.cpp    # IP checker (getaddrinfo, GetAdaptersAddresses / getifaddrs)
│   ├── ping.cpp          # ICMP ping & traceroute (raw socket)
│   ├── lan_scanner.cpp   # LAN scan (TCP connect + ICMP, /proc/net/arp)
│   └── ui.cpp            # ANSI terminal UI
├── .github/
│   └── workflows/
│       └── build.yml     # CI: Linux + Windows builds
├── CMakeLists.txt        # Cross-platform build
├── NetworkAnalyzer.sln   # Visual Studio solution
├── NetworkAnalyzer.vcxproj
└── README.md
```

## Requirements

| Platform | Requirement |
|---|---|
| Windows | Windows 10+, Visual Studio 2019+ (v143 toolset), C++17 |
| Linux | GCC 9+ or Clang 10+, CMake 3.16+, C++17 |

## CI/CD

GitHub Actions automatically builds on every push:
- **Linux**: Ubuntu latest, GCC, CMake Release
- **Windows**: Windows latest, MSVC 2022, CMake Release

## Commit on GitHub

```bash
cd NetworkAnalyzer
git init
git add .
git commit -m "feat: initial Network Analyzer v1.0"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/NetworkAnalyzer.git
git push -u origin main
```
