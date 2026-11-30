# API Documentation Sample

## Smart Industrial Monitoring Platform API

**Document type:** API Reference  
**API version:** 1.0.0  
**Audience:** Software developers and system integrators  
**Sample:** Fictional API documentation for portfolio demonstration

## 1. Overview

The Smart Industrial Monitoring Platform API provides access to industrial device information, device status, and sensor measurement data.

Applications can use the API to retrieve registered devices, obtain details for a specific device, and access measurement records.

### 1.1 API Base URL

```text
https://api.smartmonitor.example/v1
```

The URL is an example server and does not represent a live API.

### 1.2 Available Operations

| HTTP method | Endpoint | Description |
|---|---|---|
| GET | `/devices` | Retrieves a list of registered industrial devices |
| GET | `/devices/{deviceId}` | Retrieves details for a specific device |
| GET | `/devices/{deviceId}/measurements` | Retrieves measurement records for a specific device |

## 2. Authentication

The API uses HTTP Bearer authentication with JSON Web Tokens (JWT).

Include the access token in the `Authorization` header of each authenticated request.

### Request Header

```http
Authorization: Bearer <access_token>
```

All three API operations require authentication.

### Authentication Error

**HTTP status code:** `401 Unauthorized`

The response indicates that authentication credentials are missing or invalid.

## 3. Retrieve the Device List

Retrieves a list of industrial devices registered in the monitoring platform.

### HTTP Request

```http
GET /devices
```

### Query Parameters

| Parameter | Data type | Required | Description |
|---|---|---|---|
| `page` | Integer | No | Page number to retrieve. Default value: `1`. Minimum value: `1`. |
| `pageSize` | Integer | No | Number of devices to return per page. Default value: `20`. Minimum value: `1`. Maximum value: `100`. |

### Example Request

```bash
curl -X GET "https://api.smartmonitor.example/v1/devices?page=1&pageSize=20" \
  -H "Authorization: Bearer <access_token>"
```

### Successful Response

**HTTP status code:** `200 OK`

The response contains the device records and pagination information.

| Property | Data type | Description |
|---|---|---|
| `items` | Array | List of device objects |
| `page` | Integer | Current page number |
| `pageSize` | Integer | Number of records per page |

Each object in the `items` array follows the Device schema.

### Error Responses

| HTTP status code | Description |
|---|---|
| `400 Bad Request` | Invalid pagination parameter values |
| `401 Unauthorized` | Authentication credentials are missing or invalid |

## 4. Retrieve Device Details

Retrieves details for a specific industrial device.

### HTTP Request

```http
GET /devices/{deviceId}
```

### Path Parameters

| Parameter | Data type | Required | Description |
|---|---|---|---|
| `deviceId` | String | Yes | Unique identifier of the device |

**Example value:** `DEV-1001`

### Example Request

```bash
curl -X GET "https://api.smartmonitor.example/v1/devices/DEV-1001" \
  -H "Authorization: Bearer <access_token>"
```

### Successful Response

**HTTP status code:** `200 OK`

The response contains the device object.

The Device schema defines the following properties:

| Property | Data type | Description |
|---|---|---|
| `deviceId` | String | Unique identifier assigned to the device |
| `name` | String | User-defined name of the industrial device |
| `status` | String | Current operational status: `online`, `offline`, or `warning` |
| `location` | String | Physical or logical location of the device |

The `deviceId`, `name`, and `status` properties are required.

### Error Responses

| HTTP status code | Description |
|---|---|
| `401 Unauthorized` | Authentication credentials are missing or invalid |
| `404 Not Found` | The specified device was not found |

## 5. Retrieve Device Measurements

Retrieves sensor measurements for a specific industrial device. Results can be filtered by a date and time range and retrieved using pagination.

### HTTP Request

```http
GET /devices/{deviceId}/measurements
```

### Path Parameters

| Parameter | Data type | Required | Description |
|---|---|---|---|
| `deviceId` | String | Yes | Unique identifier of the device |

**Example value:** `DEV-1001`

### Query Parameters

| Parameter | Data type | Required | Description |
|---|---|---|---|
| `startTime` | String (date-time) | No | Start of the measurement time range in ISO 8601 format |
| `endTime` | String (date-time) | No | End of the measurement time range in ISO 8601 format |
| `page` | Integer | No | Page number to retrieve. Default value: `1`. Minimum value: `1`. |
| `pageSize` | Integer | No | Number of measurements per page. Default value: `20`. Minimum value: `1`. Maximum value: `100`. |

When both date-time parameters are provided, `startTime` is earlier than or equal to `endTime`.

The `endTime` parameter is later than or equal to `startTime`.

### Example Request

```bash
curl -X GET "https://api.smartmonitor.example/v1/devices/DEV-1001/measurements?startTime=2026-11-20T08:00:00Z&endTime=2026-11-20T10:00:00Z&page=1&pageSize=20" \
  -H "Authorization: Bearer <access_token>"
```

### Successful Response

**HTTP status code:** `200 OK`

The response contains measurement records and pagination information.

| Property | Data type | Description |
|---|---|---|
| `items` | Array | List of measurement objects |
| `page` | Integer | Current page number |
| `pageSize` | Integer | Number of records per page |

Each object in the `items` array follows the Measurement schema.

### Measurement Object Properties

| Property | Data type | Description |
|---|---|---|
| `measurementId` | String | Unique identifier of the measurement record |
| `deviceId` | String | Identifier of the device that produced the measurement |
| `metric` | String | Name of the measured parameter |
| `value` | Number (double) | Recorded measurement value |
| `unit` | String | Unit of measurement |
| `timestamp` | String (date-time) | Date and time when the measurement was recorded |

The properties listed above are required.

### Error Responses

| HTTP status code | Description |
|---|---|
| `400 Bad Request` | Invalid date range or query parameter values |
| `401 Unauthorized` | Authentication credentials are missing or invalid |
| `404 Not Found` | The specified device was not found |

## 6. Data Schemas

### 6.1 Device

The Device object represents an industrial device registered in the monitoring platform.

| Property | Example |
|---|---|
| `deviceId` | `DEV-1001` |
| `name` | `Main Panel Temperature Sensor` |
| `status` | `online` |
| `location` | `Main Electrical Room` |

The `status` property supports the following values:

- `online`
- `offline`
- `warning`

### 6.2 Measurement

The Measurement object represents a sensor measurement recorded by a device.

| Property | Example |
|---|---|
| `measurementId` | `MEAS-5001` |
| `deviceId` | `DEV-1001` |
| `metric` | `temperature` |
| `value` | `42.6` |
| `unit` | `°C` |
| `timestamp` | `2026-11-20T09:15:00Z` |

## 7. API Specification

The OpenAPI 3.0.3 specification defines the API operations, authentication requirements, request parameters, response structures, and data schemas.

Refer to the OpenAPI specification in the Smart Industrial Monitoring Platform project for the complete API definition.

## Portfolio Sample Disclaimer

This API documentation is based on a fictional industrial monitoring platform developed as an independent portfolio project. The server URL and example data are illustrative and do not represent a production service.