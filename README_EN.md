# USBIP Server

## Features

- ✅ Complete USBIP protocol implementation (device listing, device import)
- ✅ Automatic USB device discovery and management
- ✅ HTTP RESTful API interface
- ✅ Vue.js modern management interface
- ✅ Cross-platform support (primarily Linux)
- ✅ CMake build system

## Running the Service

### Start USBIP Service

```bash
# Start service (default ports: USBIP-3240, HTTP-8080)
./usbipd-server

# Use custom ports
./usbipd-server --usbip-port 3240 --http-port 8080

# Run in background
nohup ./usbipd-server > /var/log/usbipd.log 2>&1 &
```

### Command Line Parameters

| Parameter | Short | Description | Default |
|-----------|-------|-------------|---------|
| `--usbip-port` | `-u` | USBIP service port | 3240 |
| `--http-port` | `-w` | HTTP management port | 8080 |
| `--help` | `-h` | Show help information | - |
| `--version` | `-v` | Show version information | - |

### Verify Service Status

```bash
# Check USBIP service
netstat -tlnp | grep 3240

# Check HTTP service
curl http://localhost:8080/api/devices

# View system logs
tail -f /var/log/usbipd.log
```

## Usage Instructions

### Web Management Interface

After starting the service, access via browser:
- **Management Interface**: http://localhost:8080
- **API Interface**: http://localhost:8080/api/devices

### Features

1. **Automatic Device Discovery**: Automatically scans system USB devices on service startup
2. **Real-time Status Monitoring**: Real-time updates of device connection status
3. **Device Management**: View device details, remove devices
4. **RESTful API**: Complete HTTP API interface

### API Interface

#### Get Device List
```bash
GET /api/devices
```

Response Example:
```json
{
  "devices": [
    {
      "busId": "1-1",
      "devicePath": "/dev/bus/usb/001/001",
      "attached": false,
      "descriptor": {
        "vendorId": "8086",
        "productId": "1234",
        "deviceClass": 9,
        "deviceSubClass": 0,
        "deviceProtocol": 0,
        "maxPacketSize": 64,
        "numConfigurations": 1
      }
    }
  ],
  "count": 1
}
```

#### Get Device Details
```bash
GET /api/devices/{busId}
```

#### Remove Device
```bash
DELETE /api/devices/{busId}
```

## USBIP Client Usage

### Linux Client Connection

```bash
# Load USBIP kernel modules
sudo modprobe usbip-core
sudo modprobe usbip-host

# View remote device list
usbip list -r 192.168.1.100

# Connect device
usbip attach -r 192.168.1.100 -b 1-1

# Disconnect device
usbip detach -p 0
```

## License

This project is licensed under the MIT License.

## Contributing

We welcome issue submissions and pull requests to improve the project.

## Interface Screenshots

![Interface Screenshot 1](111.png)
![Interface Screenshot 2](222.png)
![Interface Screenshot 3](333.png)
![Interface Screenshot 4](444.png)