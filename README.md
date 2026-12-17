# NetInfo

NetInfo is a cross-platform terminal tool (Windows/Linux) for viewing network information and running common diagnostics from an interactive menu.

## Features
- Network Interfaces: list interface name, IPs, MAC, MTU, status
- IP Information: local IPv4/IPv6 per interface and public IP lookup
- DNS: show configured DNS servers (Windows via PowerShell, Linux via /etc/resolv.conf)
- Default Gateway: show IPv4/IPv6 gateways and metrics
- Routing Table: display routes with interface, gateway, metric, protocol
- Active Connections: list connections (TCP/UDP), listening ports, group by process
- Ping: single host, multiple common hosts, and a simple connectivity test

## Installation

### Prerequisites

- Go 1.25.1 or newer
- Git
- Linux only: `iproute2` for gateway and routing information
- Windows: PowerShell

Verify the installed Go version:

```bash
go version
git --version
```

### Windows

Install Git and Go, then open PowerShell and run:

```powershell
git clone https://github.com/truongtvn6/NetInfo.git
cd NetInfo
go mod download
go build -o netinfo.exe .
.\netinfo.exe
```

To run NetInfo from any directory, install it to your Go binary directory:

```powershell
go install .
$env:Path += ";$(go env GOPATH)\bin"
netinfo
```

To make the `PATH` change permanent, add `$(go env GOPATH)\bin` to your user environment variables.

### Ubuntu / Debian

Install the system package and Go from a source that provides Go 1.25.1 or newer:

```bash
sudo apt update
sudo apt install -y git iproute2
```

Clone, download dependencies, and build:

```bash
git clone https://github.com/truongtvn6/NetInfo.git
cd NetInfo
go mod download
go build -o netinfo .
./netinfo
```

To install NetInfo for the current user:

```bash
mkdir -p ~/.local/bin
install -m 755 netinfo ~/.local/bin/netinfo
echo 'export PATH="$PATH:$HOME/.local/bin"' >> ~/.bashrc
source ~/.bashrc
netinfo
```

Some connection or process views may require elevated privileges:

```bash
sudo netinfo
```

### Run from source

After cloning the repository, you can start NetInfo without creating a binary:

```bash
go run .
```

## Usage
Run the program, then use the arrow keys and Enter to select menu items.

Main menu options include:
- Network Interfaces
- IP Information
- DNS Servers
- Default Gateway
- Routing Table
- Active Connections
- Ping Test
- Exit

## Notes & Troubleshooting
- Linux: ensure `iproute2` is installed for route/gateway features.
- Public IP lookup uses multiple endpoints with timeouts; if the network is restricted, this may fail gracefully.
- Some features (e.g., listing active connections/processes) might require elevated privileges on certain systems.

## Dependencies (Go modules)
- github.com/shirou/gopsutil/v3 (system/network info)
- github.com/manifoldco/promptui (interactive prompts)
- github.com/olekukonko/tablewriter (table output)
- github.com/fatih/color (colored output)

## License
MIT