# Real-Time Data Analytics Dashboard

This project demonstrates a **real-time multi-tenant analytics dashboard** built with a **React frontend**, **Node.js/Express backend**, and **MongoDB** database — all orchestrated using **Docker Compose**.  
It provides **isolated analytics for multiple tenants**, with **dynamic dashboards**, **JWT authentication**, and **containerized deployment** for scalability and modularity.

## 📁 Project Structure
├── client/
│ ├── Dockerfile
│ ├── package.json
│ ├── public/
│ │ └── index.html (Loads Tailwind)
│ └── src/
│ ├── App.jsx (Main React app)
│ └── api.js (Axios API client)
│
├── server/
│ ├── Dockerfile
│ ├── package.json
│ ├── src/
│ │ └── server.js (Express API & DB logic)
│ └── .env.example (Environment variable guide)
│
├── loadgen/ (Optional)
│ └── Scripts for generating load or simulating analytics events
│
├── docker-compose.yml (Main orchestrator)
├── package.json
└── README.md


---

## ⚙️ Tech Stack

**Frontend:** React, TailwindCSS  
**Backend:** Node.js, Express  
**Database:** MongoDB  
**Communication:** Axios  
**Containerization:** Docker, Docker Compose  
**Authentication:** JWT  
**Visualization:** Real-time analytics with dynamic chart updates  
**Ports:**
- Frontend → `3000`
- Backend → `4000`
- MongoDB → `27017`

## 🚀 How to Run the Project
Follow the steps below to set up and run the Real-Time Data Analytics Dashboard locally using Docker.

**🧩 Prerequisites**
Make sure you have the following installed:
Node.js (v18 or above)
Docker
Docker Compose
Git (optional, for cloning)

**⚙️ 1. Clone the Repository**
git clone <repository-url>
cd realtime-analytics-dashboard

**📦 2. Install Dependencies (Optional - For Local Non-Docker Run)**
If you want to run it locally without Docker (for development):
cd client
npm install
cd ../server
npm install

**🐳 3. Build and Start Docker Containers**
Use Docker Compose to build and start all services (client, server, and load generator):

docker-compose up --build
This will:
Start the backend server (Node.js + WebSocket)
Launch the frontend client (React)
Optionally start the load generator for streaming data

**🌐 4. Access the Application**
Once the containers are up, visit:
http://localhost:3000
You should see the Real-Time Analytics Dashboard load in your browser.

**⚡ 5. Generate Real-Time Data**
If your dashboard uses a load generator for simulating events:

Open a new terminal window.

Navigate to the loadgen folder:
cd loadgen
Run the generator:
node load.js
or (if running in Docker)
docker exec -it loadgen-container-name node load.js
You’ll see logs such as:
Event sent
Event sent
Event sent...
The dashboard at http://localhost:3000 will update in real-time with new data points.

**🧰 6. To Stop the Application**
To stop all running containers:
docker-compose down

**Thank You**
## - Aparna Debnath(23IBD70006)

