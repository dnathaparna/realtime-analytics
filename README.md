# Realtime Analytics Dashboard

A real-time analytics dashboard system that streams and visualizes metrics using WebSockets. This project demonstrates event ingestion, real-time aggregation, and live data visualization with automatic replay capabilities.

## 🚀 Features

- **Real-time Metrics Streaming**: Live data updates via WebSockets
- **Automatic Replay**: Clients can catch up on missed metrics when reconnecting
- **Time-Series Visualization**: Interactive charts showing events per second (EPS) and other metrics
- **Persistent Storage**: MongoDB-backed data persistence
- **Load Testing**: Built-in load generator for testing and demonstration
- **Dockerized Deployment**: One-command deployment with Docker Compose
- **Auto-reconnection**: Client automatically reconnects and syncs missed data

## 📋 Prerequisites

- **Docker** and **Docker Compose** (recommended)
- OR for local development:
  - **Node.js** (v20 or higher)
  - **MongoDB** (v6.0 or higher)
  - **npm** or **yarn**

## 🏗️ Architecture

The application consists of three main components:

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   Client    │◄────────┤   Server    │────────►│   MongoDB   │
│  (React)    │ Socket  │ (Express +  │         │  Database   │
│             │  .IO    │  Socket.IO) │         │             │
└─────────────┘         └─────────────┘         └─────────────┘
                               ▲
                               │
                               │ HTTP POST
                        ┌──────┴──────┐
                        │  Load Gen   │
                        │  (Optional) │
                        └─────────────┘
```

### Components:

1. **Server** (`/server`): Node.js backend with Express and Socket.IO
   - Handles event ingestion via REST API
   - Computes and broadcasts real-time metrics
   - Stores aggregated data in MongoDB
   - Provides replay functionality for reconnecting clients

2. **Client** (`/client`): React-based dashboard
   - Real-time visualization using Chart.js
   - WebSocket connection for live updates
   - Local storage for tracking last seen metrics
   - Automatic replay on reconnection

3. **Load Generator** (`/loadgen`): Simulates traffic
   - Sends periodic events to the server
   - Useful for testing and demonstrations

## 🚢 Quick Start with Docker

The easiest way to run the entire stack:

```bash
# Clone the repository
git clone https://github.com/dnathaparna/realtime-analytics.git
cd realtime-analytics

# Start all services
docker-compose up --build

# Access the dashboard at http://localhost:3000
# Server API available at http://localhost:4000
```

This will start:
- MongoDB on port `27017`
- Server on port `4000`
- Client on port `3000`

## 💻 Local Development Setup

### 1. Setup MongoDB

Start MongoDB locally or use a cloud instance:

```bash
# Using Docker
docker run -d -p 27017:27017 mongo:6.0

# Or install MongoDB locally
```

### 2. Setup and Run Server

```bash
cd server
npm install
npm start
```

The server will run on `http://localhost:4000`

### 3. Setup and Run Client

```bash
cd client
npm install
npm start
```

The client will run on `http://localhost:3000`

### 4. (Optional) Run Load Generator

```bash
cd loadgen
npm install
node load.js
```

This will send events to the server every second.

## 📁 Project Structure

```
realtime-analytics/
├── server/               # Backend application
│   ├── src/
│   │   ├── server.js    # Main server file
│   │   ├── models/      # MongoDB models
│   │   ├── aggregates/  # Aggregation logic
│   │   ├── auth.js      # Authentication (if applicable)
│   │   └── validate.js  # Input validation
│   ├── Dockerfile
│   └── package.json
│
├── client/               # Frontend React application
│   ├── src/
│   │   ├── App.js       # Main app component
│   │   ├── components/
│   │   │   ├── Dashboard.jsx  # Main dashboard
│   │   │   └── ChartPanel.js  # Chart components
│   │   └── index.js
│   ├── public/
│   ├── Dockerfile
│   └── package.json
│
├── loadgen/              # Load testing tool
│   ├── load.js          # Event generator
│   └── package.json
│
├── docker-compose.yml    # Docker orchestration
└── README.md            # This file
```

## 🔌 API Documentation

### Server Endpoints

#### `GET /health`
Health check endpoint.

**Response:**
```json
{
  "ok": true
}
```

#### `POST /ingest`
Ingest events and trigger metric computation.

**Request Body:**
```json
{
  "ts": "2024-01-01T00:00:00.000Z",
  "route": "/home",
  "status": 200
}
```

**Response:**
```json
{
  "ok": true
}
```

#### `GET /replay?since=<timestamp>`
Retrieve historical aggregated metrics.

**Query Parameters:**
- `since`: Unix timestamp (milliseconds) or ISO date string

**Response:**
```json
{
  "ok": true,
  "rows": [
    {
      "ts": "2024-01-01T00:00:00.000Z",
      "payload": {
        "activeUsers": 42,
        "eps": 15,
        "topRoutes": [...],
        "errorRate": 0.05
      }
    }
  ]
}
```

### WebSocket Events

#### Client → Server

**`hello`**: Initial handshake with optional last seen timestamp
```javascript
socket.emit('hello', { lastSeen: 1234567890000 });
```

#### Server → Client

**`metrics`**: Real-time metric update
```javascript
socket.on('metrics', (data) => {
  // data: { ts, payload }
});
```

**`replay`**: Historical metrics (sent after `hello`)
```javascript
socket.on('replay', (rows) => {
  // rows: array of historical metric objects
});
```

## 🛠️ Technologies Used

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **Socket.IO** - WebSocket library
- **Mongoose** - MongoDB ODM
- **MongoDB** - Database

### Frontend
- **React** - UI library
- **Chart.js** - Data visualization
- **react-chartjs-2** - React wrapper for Chart.js
- **Socket.IO Client** - WebSocket client

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

## 🔧 Configuration

### Environment Variables

Server (`/server`):
- `MONGO_URI` - MongoDB connection string (default: `mongodb://mongo:27017/realtime`)
- `JWT_SECRET` - Secret for JWT authentication (default: `dev-secret`)
- `ALLOWED_ORIGINS` - CORS allowed origins (default: `*`)
- `PORT` - Server port (default: `4000`)

Client (`/client`):
- Update `SOCKET_URL` in `src/components/Dashboard.jsx` to point to your server

## 🧪 Testing

### Server Tests
```bash
cd server
npm test  # If tests are configured
```

### Client Tests
```bash
cd client
npm test
```

### Load Testing
```bash
cd loadgen
node load.js
```

## 📊 Monitoring

Once running, you can monitor:
- **Client Dashboard**: Real-time charts at `http://localhost:3000`
- **Server Health**: `http://localhost:4000/health`
- **MongoDB**: Connect to `mongodb://localhost:27017/realtime`

## 🐛 Troubleshooting

### Common Issues

1. **Port already in use**
   - Change ports in `docker-compose.yml` or stop conflicting services

2. **Cannot connect to MongoDB**
   - Ensure MongoDB is running
   - Check `MONGO_URI` environment variable

3. **WebSocket connection fails**
   - Verify server is running
   - Check CORS settings
   - Update `SOCKET_URL` in client code

4. **Dashboard shows no data**
   - Run the load generator: `cd loadgen && node load.js`
   - Check browser console for errors
   - Verify WebSocket connection in Network tab

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👥 Authors

- [@dnathaparna](https://github.com/dnathaparna)

## 🙏 Acknowledgments

- Built with [Create React App](https://create-react-app.dev/)
- Uses [Chart.js](https://www.chartjs.org/) for visualizations
- Powered by [Socket.IO](https://socket.io/) for real-time communication
