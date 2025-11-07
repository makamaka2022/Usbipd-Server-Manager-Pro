# USBIP Server

## 功能特性

- ✅ 完整的USBIP协议实现（设备列表、设备导入）
- ✅ USB设备自动发现和管理
- ✅ HTTP RESTful API接口
- ✅ Vue.js现代化管理界面
- ✅ 跨平台支持（Linux为主）
- ✅ CMake构建系统



## 运行服务

### 启动USBIP服务

# 启动服务（默认端口：USBIP-3240, HTTP-8080）
./usbipd-server

# 使用自定义端口
./usbipd-server --usbip-port 3240 --http-port 8080

# 后台运行
nohup ./usbipd-server > /var/log/usbipd.log 2>&1 &
```

### 命令行参数

| 参数 | 缩写 | 说明 | 默认值 |
|------|------|------|--------|
| `--usbip-port` | `-u` | USBIP服务端口 | 3240 |
| `--http-port` | `-w` | HTTP管理端口 | 8080 |
| `--help` | `-h` | 显示帮助信息 | - |
| `--version` | `-v` | 显示版本信息 | - |

### 验证服务状态

```bash
# 检查USBIP服务
netstat -tlnp | grep 3240

# 检查HTTP服务
curl http://localhost:8080/api/devices

# 查看系统日志
tail -f /var/log/usbipd.log
```

## 使用说明

### Web管理界面

启动服务后，通过浏览器访问：
- **管理界面**: http://localhost:8080
- **API接口**: http://localhost:8080/api/devices

### 功能特性

1. **设备自动发现**：服务启动时自动扫描系统USB设备
2. **实时状态监控**：设备连接状态实时更新
3. **设备管理**：查看设备详情、移除设备
4. **RESTful API**：完整的HTTP API接口

### API接口

#### 获取设备列表
```bash
GET /api/devices
```

响应示例：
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

#### 获取设备详情
```bash
GET /api/devices/{busId}
```

#### 移除设备
```bash
DELETE /api/devices/{busId}
```

## USBIP客户端使用

### Linux客户端连接

```bash
# 加载USBIP内核模块
sudo modprobe usbip-core
sudo modprobe usbip-host

# 查看远程设备列表
usbip list -r 192.168.1.100

# 连接设备
usbip attach -r 192.168.1.100 -b 1-1

# 断开设备
usbip detach -p 0
```

## 许可证

本项目采用MIT许可证。

## 贡献

欢迎提交Issue和Pull Request来改进项目。

## 界面截图

![界面截图1](111.png)
![界面截图2](222.png)
![界面截图3](333.png)
![界面截图4](444.png)
