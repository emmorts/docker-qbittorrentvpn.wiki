# Environment Variables

This page provides detailed documentation for all environment variables supported by the qBittorrent VPN container. Environment variables allow you to configure the container's behavior without modifying the container itself.

## Core Configuration

### VPN_ENABLED
- **Purpose**: Controls whether VPN functionality is enabled
- **Default**: `yes`
- **Valid Values**: `yes`, `no`, `true`, `false`, `1`, `0`
- **Required**: Yes
- **Example**: `VPN_ENABLED=yes`
- **Notes**: When disabled, the container runs without VPN protection. Use with caution.

### VPN_TYPE
- **Purpose**: Specifies which VPN protocol to use
- **Default**: `openvpn`
- **Valid Values**: `wireguard`, `openvpn`
- **Required**: Yes, when `VPN_ENABLED=yes`
- **Example**: `VPN_TYPE=wireguard`
- **Notes**: Changing this requires corresponding configuration files in either `/config/wireguard/` or `/config/openvpn/`

### LAN_NETWORK
- **Purpose**: Defines local network(s) that should bypass the VPN
- **Default**: None
- **Format**: Comma-separated list of CIDR notation networks
- **Required**: Yes
- **Example**: `LAN_NETWORK=192.168.0.0/24,10.0.0.0/24`
- **Notes**: 
  - Must include your Docker host's network
  - Include IPv6 networks if using IPv6
  - Incorrect configuration can break local access

## VPN Authentication

### VPN_USERNAME
- **Purpose**: Username for OpenVPN authentication
- **Default**: None
- **Required**: No
- **Example**: `VPN_USERNAME=myusername`
- **Notes**: Only used with OpenVPN configurations that require authentication

### VPN_PASSWORD
- **Purpose**: Password for OpenVPN authentication
- **Default**: None
- **Required**: No
- **Example**: `VPN_PASSWORD=mypassword`
- **Notes**: Only used with OpenVPN configurations that require authentication

## Network Configuration

### NAME_SERVERS
- **Purpose**: DNS servers to use for name resolution
- **Default**: `1.1.1.1,1.0.0.1`
- **Format**: Comma-separated list of IP addresses
- **Required**: No
- **Example**: `NAME_SERVERS=8.8.8.8,8.8.4.4`
- **Notes**: Uses Cloudflare DNS by default. Consider your VPN provider's DNS servers if available.

### LEGACY_IPTABLES
- **Purpose**: Forces use of legacy iptables instead of nftables
- **Default**: `no`
- **Valid Values**: `yes`, `no`, `true`, `false`, `1`, `0`
- **Required**: No
- **Example**: `LEGACY_IPTABLES=yes`
- **Notes**: May be needed on older systems or certain NAS devices

### ADDITIONAL_PORTS
- **Purpose**: Opens additional ports through the firewall
- **Default**: None
- **Format**: Comma-separated list of port numbers
- **Required**: No
- **Example**: `ADDITIONAL_PORTS=8112,9117`
- **Notes**: Use for integration with other services that need to connect to qBittorrent

## Security

### ENABLE_SSL
- **Purpose**: Controls HTTPS for the WebUI
- **Default**: `yes`
- **Valid Values**: `yes`, `no`, `true`, `false`, `1`, `0`
- **Required**: No
- **Example**: `ENABLE_SSL=no`
- **Notes**: 
  - Self-signed certificate is automatically generated
  - Disable only if running behind a reverse proxy handling SSL

## File Permissions

### PUID
- **Purpose**: User ID for file ownership
- **Default**: `99`
- **Valid Values**: Any valid UID number
- **Required**: No
- **Example**: `PUID=1000`
- **Notes**: Should match the UID of your user on the host system

### PGID
- **Purpose**: Group ID for file ownership
- **Default**: `100`
- **Valid Values**: Any valid GID number
- **Required**: No
- **Example**: `PGID=1000`
- **Notes**: Should match the GID of your user's group on the host system

### UMASK
- **Purpose**: Sets file permission mask
- **Default**: `002`
- **Valid Values**: Valid umask values
- **Required**: No
- **Example**: `UMASK=022`
- **Notes**: Controls default permissions for newly created files

## Health Checks

### HEALTH_CHECK_HOST
- **Purpose**: Host to ping for connection testing
- **Default**: `one.one.one.one`
- **Required**: No
- **Example**: `HEALTH_CHECK_HOST=8.8.8.8`
- **Notes**: Should be a reliable host that responds to ICMP ping

### HEALTH_CHECK_INTERVAL
- **Purpose**: Time between connection checks (seconds)
- **Default**: `300`
- **Required**: No
- **Example**: `HEALTH_CHECK_INTERVAL=60`
- **Notes**: Lower values increase check frequency but add overhead

### HEALTH_CHECK_SILENT
- **Purpose**: Suppresses "Network is up" messages
- **Default**: `1`
- **Valid Values**: `0`, `1`
- **Required**: No
- **Example**: `HEALTH_CHECK_SILENT=0`
- **Notes**: Set to `0` for verbose logging

### HEALTH_CHECK_AMOUNT
- **Purpose**: Number of pings per health check
- **Default**: `1`
- **Required**: No
- **Example**: `HEALTH_CHECK_AMOUNT=3`
- **Notes**: Higher values provide more reliable checks but increase overhead

### VPN_QUALITY_CHECK_DISABLE
- **Purpose**: Completely disable VPN quality monitoring
- **Default**: `no`
- **Valid Values**: `yes`, `no`, `true`, `false`, `1`, `0`
- **Required**: No
- **Example**: `VPN_QUALITY_CHECK_DISABLE=yes`
- **Notes**: Set to `yes` if you prefer to use only the basic health checks

### VPN_QUALITY_CHECK_INTERVAL
- **Purpose**: Time between VPN quality checks (seconds)
- **Default**: `3600`
- **Required**: No
- **Example**: `VPN_QUALITY_CHECK_INTERVAL=7200`
- **Notes**: Controls how frequently the container performs detailed VPN quality assessments

### VPN_QUALITY_CHECK_SPEED
- **Purpose**: Enable throughput testing in quality checks
- **Default**: `no`
- **Valid Values**: `yes`, `no`, `true`, `false`, `1`, `0`
- **Required**: No
- **Example**: `VPN_QUALITY_CHECK_SPEED=yes`
- **Notes**: When enabled, performs a small download test to measure VPN bandwidth

### RESTART_CONTAINER
- **Purpose**: Controls automatic restart on network failure
- **Default**: `yes`
- **Valid Values**: `yes`, `no`, `true`, `false`, `1`, `0`
- **Required**: No
- **Example**: `RESTART_CONTAINER=no`
- **Notes**: Disable only if you have external monitoring

## Additional Features

### INSTALL_PYTHON3
- **Purpose**: Automatically installs Python 3
- **Default**: `no`
- **Valid Values**: `yes`, `no`, `true`, `false`, `1`, `0`
- **Required**: No
- **Example**: `INSTALL_PYTHON3=yes`
- **Notes**: 
  - Increases container size
  - Only install if needed for scripts or plugins

## Example Configurations

### Basic Setup with WireGuard
```env
VPN_ENABLED=yes
VPN_TYPE=wireguard
LAN_NETWORK=192.168.0.0/24
PUID=1000
PGID=1000
```

### OpenVPN with Custom DNS
```env
VPN_ENABLED=yes
VPN_TYPE=openvpn
LAN_NETWORK=192.168.0.0/24
VPN_USERNAME=myuser
VPN_PASSWORD=mypassword
NAME_SERVERS=10.8.0.1
```

### Advanced Configuration
```env
VPN_ENABLED=yes
VPN_TYPE=wireguard
LAN_NETWORK=192.168.0.0/24,fd00::/64
PUID=1000
PGID=1000
HEALTH_CHECK_INTERVAL=60
HEALTH_CHECK_AMOUNT=3
VPN_QUALITY_CHECK_INTERVAL=1800
VPN_QUALITY_CHECK_SPEED=yes
ADDITIONAL_PORTS=9117,8112
ENABLE_SSL=no
LEGACY_IPTABLES=yes
```