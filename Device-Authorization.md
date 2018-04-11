# How to authorize a device with RPMS server

## Introduction
RPMS server has a clean device management system. Before any device connect and publish data to server, they need to register themselves to the service.

### Endpoint

`POST /api/devices/auth/self`

### Sample Request
```
{
	"mac": "<MACADDRESS OF THE DEVICE>",
	"chipId": "<CHIP ID IF AVALIABLE>"
}
```

- **mac** is the required field here
**You can poll with server sending above information and based on status determine your next action**

## Sample Responses

### Device registered

`HTTP 201 CREATED`

```
{
    "status": "created",
    "deviceID": "5abc82022fd5563aa8e7e746"
}
```

This is returned from server when your device is registered. But as its not yet **authenticated** you are not allowed to send data back to server.

### Device not authorized

`HTTP 403 FORBIDDEN`

```
{
    "message": "Device not authorized",
    "state": "unauthorized"
}
```

Device still not authorized by admin.

### Device not assigned

`HTTP 403 FORBIDDEN`

```
{
    "message": "Device not assigned",
    "state": "wait"
}
```

Device still not authorized by admin.

### Device has no topic

`HTTP 403 FORBIDDEN`

```
{
    "message": "Device not has no topic",
    "state": "wait"
}
```

Device is not still assigned to a bed. So you have to wait

### Device is operable 

`HTTP 200 OK`

```
{
    "id": "5abc83b52fd5563aa8e7e74c",
    "status": "operate",
    "mqttTopic": "some/topic/will/be/here"
}
```

Now you are ok to send data with MQTT.
Note that **id** is the unique identifier for your device.

**Further information will be given how to send data to backend**