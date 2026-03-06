# EcoBond Backend API

A comprehensive Node.js backend for environmental monitoring with CRUD operations, IoT device simulation (solar farm), and satellite imagery AI analysis.

## Features

- ✅ Complete CRUD operations (Create, Read, Update, Delete)
- ✅ RESTful API design
- ✅ Error handling middleware
- ✅ CORS support
- ✅ Environment configuration
- ✅ In-memory data storage (easily replaceable with a database)
- ✅ Comprehensive logging with Winston
- ✅ HTTP request logging with Morgan
- ✅ **IoT Solar Farm Device Simulation** - Real-time energy output monitoring
- ✅ **Satellite Imagery AI** - Forest density analysis, deforestation detection, carbon stock estimation

## Logging

The application includes comprehensive logging using **Winston** for application logs and **Morgan** for HTTP request logging.

### Log Files

Logs are stored in the `logs/` directory:

- **combined.log** - All application logs (info, warn, error)
- **error.log** - Error logs only

### Log Levels

Configure the log level in `.env`:

```
LOG_LEVEL=info  # Options: error, warn, info, debug, verbose, silly
```

### Console Output (Development)

In development mode (`NODE_ENV=development`), logs are also displayed in the console with pretty formatting and colors.

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn

## Installation

1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file (already included with defaults):

```
PORT=5000
NODE_ENV=development
```

## Running the Server

### Development mode (with auto-reload):

```bash
npm run dev
```

### Production mode:

```bash
npm start
```

The server will start at `http://localhost:5000`

## API Endpoints

### Health Check

- **GET** `/health` - Check if server is running

### Items CRUD Operations

| Method | Endpoint         | Description             |
| ------ | ---------------- | ----------------------- |
| GET    | `/api/items`     | Get all items           |
| GET    | `/api/items/:id` | Get a single item by ID |
| POST   | `/api/items`     | Create a new item       |
| PUT    | `/api/items/:id` | Update an item          |
| DELETE | `/api/items/:id` | Delete an item          |

### Solar Farm IoT Endpoints

| Method | Endpoint                               | Description                           |
| ------ | -------------------------------------- | ------------------------------------- |
| GET    | `/api/solar/devices`                   | Get all solar farm devices            |
| POST   | `/api/solar/devices`                   | Register new solar farm device        |
| GET    | `/api/solar/readings`                  | Get current readings from all devices |
| GET    | `/api/solar/devices/:deviceId/reading` | Get reading from specific device      |
| GET    | `/api/solar/devices/:deviceId/history` | Get historical data for device        |
| GET    | `/api/solar/statistics/:deviceId`      | Get device statistics                 |
| GET    | `/api/solar/statistics`                | Get all devices statistics            |
| PATCH  | `/api/solar/devices/:deviceId/status`  | Toggle device online/offline          |

### Satellite Imagery AI Endpoints

| Method | Endpoint                                        | Description                  |
| ------ | ----------------------------------------------- | ---------------------------- |
| POST   | `/api/satellite/capture`                        | Capture new satellite image  |
| GET    | `/api/satellite/regions`                        | Get available forest regions |
| GET    | `/api/satellite/analysis/forest-density`        | Analyze forest density       |
| GET    | `/api/satellite/analysis/ndvi/:region`          | Get NDVI vegetation trend    |
| GET    | `/api/satellite/analysis/deforestation/:region` | Detect deforestation pattern |
| GET    | `/api/satellite/analysis/carbon/:region`        | Estimate carbon stock        |
| GET    | `/api/satellite/metadata/:imageId`              | Get satellite image metadata |

## API Examples

### Solar Farm IoT Examples

#### Get All Devices

```bash
curl http://localhost:5000/api/solar/devices
```

Response:

```json
{
  "success": true,
  "data": [
    {
      "deviceId": "SOLAR-001",
      "farmName": "California Solar Farm",
      "isOnline": true,
      "lastUpdate": "2026-02-19T16:20:00.000Z",
      "capacity": 500
    }
  ],
  "count": 1
}
```

#### Get Current Reading

```bash
curl http://localhost:5000/api/solar/readings
```

Response:

```json
{
  "success": true,
  "data": [
    {
      "deviceId": "SOLAR-001",
      "farmName": "California Solar Farm",
      "timestamp": "2026-02-19T16:20:00.000Z",
      "output": 380.45,
      "capacity": 500,
      "efficiency": 76.09,
      "temperature": 42.3,
      "humidity": 65.2,
      "status": "online"
    }
  ],
  "count": 1
}
```

#### Add New Solar Device

```bash
curl -X POST http://localhost:5000/api/solar/devices \
  -H "Content-Type: application/json" \
  -d '{
    "deviceId": "SOLAR-004",
    "farmName": "Nevada Solar Farm",
    "capacity": 450
  }'
```

#### Get Device Statistics

```bash
curl http://localhost:5000/api/solar/statistics/SOLAR-001
```

Response:

```json
{
  "success": true,
  "data": {
    "deviceId": "SOLAR-001",
    "totalReadings": 42,
    "averageOutput": 325.67,
    "maxOutput": 485.2,
    "minOutput": 12.3,
    "averageEfficiency": 74.5,
    "timestamp": "2026-02-19T16:20:00.000Z"
  }
}
```

### Satellite Imagery AI Examples

#### Capture Satellite Image

```bash
curl -X POST http://localhost:5000/api/satellite/capture \
  -H "Content-Type: application/json" \
  -d '{
    "region": "Amazon Basin"
  }'
```

Response:

```json
{
  "success": true,
  "message": "Satellite image captured",
  "data": {
    "imageId": "SAT-1708360800000-abc12345",
    "region": "Amazon Basin",
    "timestamp": "2026-02-19T16:20:00.000Z"
  }
}
```

#### Analyze Forest Density

```bash
curl http://localhost:5000/api/satellite/analysis/forest-density?region=Amazon%20Basin
```

Response:

```json
{
  "success": true,
  "data": {
    "analysisId": "ANALYSIS-1",
    "region": "Amazon Basin",
    "imageCount": 5,
    "timestamp": "2026-02-19T16:20:00.000Z",
    "data": [
      {
        "imageId": "SAT-xxx",
        "region": "Amazon Basin",
        "timestamp": "2026-02-19T16:15:00.000Z",
        "forestDensity": 78.5,
        "cloudCoverage": 15.2,
        "confidence": 84.8,
        "quality": "high",
        "analysisTime": 3245
      }
    ],
    "averageDensity": 76.34
  }
}
```

#### Detect Deforestation Trend

```bash
curl http://localhost:5000/api/satellite/analysis/deforestation/Amazon%20Basin?days=30
```

Response:

```json
{
  "success": true,
  "data": {
    "region": "Amazon Basin",
    "daysAnalyzed": 30,
    "imagesSampled": 8,
    "deforestationDetected": false,
    "overallTrend": "stable",
    "timestamp": "2026-02-19T16:20:00.000Z"
  }
}
```

#### Estimate Carbon Stock

```bash
curl http://localhost:5000/api/satellite/analysis/carbon/Congo%20Basin
```

Response:

```json
{
  "success": true,
  "data": {
    "region": "Congo Basin",
    "sampledImages": 3,
    "averageCarbonPerImage": 2847.5,
    "totalCarbonEstimate": 8542.5,
    "unit": "tons CO2 equivalent",
    "timestamp": "2026-02-19T16:20:00.000Z"
  }
}
```

#### Get NDVI Vegetation Trend

```bash
curl http://localhost:5000/api/satellite/analysis/ndvi/Southeast%20Asia
```

Response:

```json
{
  "success": true,
  "data": {
    "region": "Southeast Asia",
    "sampledImages": 5,
    "averageNDVI": 0.724,
    "ndviValues": [
      {
        "imageId": "SAT-xxx",
        "region": "Southeast Asia",
        "timestamp": "2026-02-19T16:10:00.000Z",
        "ndvi": 0.7245,
        "interpretation": "Dense vegetation"
      }
    ],
    "timestamp": "2026-02-19T16:20:00.000Z"
  }
}
```

#### Get Available Regions

```bash
curl http://localhost:5000/api/satellite/regions
```

Response:

```json
{
  "success": true,
  "data": {
    "regions": [
      "Amazon Basin",
      "Congo Basin",
      "Southeast Asia",
      "Boreal Forest"
    ],
    "capturedCount": 0,
    "totalImagesProcessed": 0
  }
}
```

### Get Single Item

```bash
GET /api/items/1
```

### Create New Item

```bash
POST /api/items
Content-Type: application/json

{
  "title": "New Item",
  "description": "Item description"
}
```

Response:

```json
{
  "success": true,
  "message": "Item created successfully",
  "data": {
    "id": 3,
    "title": "New Item",
    "description": "Item description",
    "createdAt": "2026-02-19T10:30:00.000Z"
  }
}
```

### Update Item

```bash
PUT /api/items/1
Content-Type: application/json

{
  "title": "Updated Title",
  "description": "Updated description"
}
```

### Delete Item

```bash
DELETE /api/items/1
```

## Project Structure

```
ecoBond-backend/
├── controllers/
│   └── itemController.js    # CRUD logic with logging
├── models/
│   └── Item.js              # Data model
├── routes/
│   └── items.js             # API routes
├── utils/
│   ├── logger.js            # Winston logger configuration
│   └── morgan.js            # Morgan HTTP logger middleware
├── logs/
│   ├── combined.log         # All logs
│   └── error.log            # Error logs only
├── index.js                 # Main server file
├── package.json             # Dependencies
├── .env                     # Environment variables
├── .gitignore               # Git ignore rules
└── README.md                # This file
```

## Database Integration

Currently, this backend uses in-memory storage. To integrate a database (MongoDB, PostgreSQL, etc.):

1. Update `models/Item.js` to use your database library
2. Install the appropriate database driver
3. Update connection strings in `.env`

## Error Handling

The API returns appropriate HTTP status codes:

- `200` - Success
- `201` - Created
- `400` - Bad request
- `404` - Not found
- `500` - Server error

## What Gets Logged

- **Server startup** - Logs when the server starts on a specific port
- **HTTP requests** - Morgan middleware logs all incoming HTTP requests with method, path, status code, response time
- **CRUD operations** - Create, read, update, and delete operations are logged with item IDs
- **Errors** - All errors are logged with full stack traces
- **Warnings** - Resource not found and validation failures are logged as warnings
- **Health checks** - Health check endpoint requests are logged

Example log entries:

```json
{"level":"info","message":"Server running on http://localhost:5000","timestamp":"2026-02-19 16:14:22"}
{"level":"info","message":"Fetching all items","timestamp":"2026-02-19 16:15:00"}
{"level":"info","message":"Item created successfully with ID: 3","timestamp":"2026-02-19 16:15:05"}
```

## Next Steps

- Add authentication (JWT)
- Integrate with a database (MongoDB, PostgreSQL)
- Add input validation
- Write unit and integration tests
- Add API documentation (Swagger/OpenAPI)
