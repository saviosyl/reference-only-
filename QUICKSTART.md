# MetaMech Simulation Studio - Quick Start Guide

Get up and running in 5 minutes!

---

## Prerequisites

- Node.js 18+
- PostgreSQL 14+
- Modern browser (Chrome/Firefox/Edge)

---

## Installation (5 Minutes)

### 1. Database Setup (1 min)

```bash
# Create database
createdb metamech_simulation

# Import schema
psql metamech_simulation < backend/schema.sql
```

### 2. Backend Setup (2 min)

```bash
cd backend

# Install dependencies
npm install

# Create .env file
cat > .env << EOF
PORT=3001
NODE_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_NAME=metamech_simulation
DB_USER=postgres
DB_PASSWORD=your_password
JWT_SECRET=$(openssl rand -base64 48)
FRONTEND_URL=http://localhost:5173
EOF

# Start backend
npm run dev
```

### 3. Frontend Setup (2 min)

```bash
# Open new terminal
cd frontend

# Install dependencies
npm install

# Start frontend
npm run dev
```

---

## Access Application

**Open:** http://localhost:5173

1. Click **"Create Account"**
2. Register with email + password
3. You'll land on the **Dashboard**
4. Click **"New Project"** to start!

---

## First Simulation (2 Minutes)

### Quick Tutorial

1. **In the Editor:**
   - Left panel shows **Component Library**
   - Click **Process** tab

2. **Add Components:**
   - Click **"Source"** (spawns items)
   - Click **"Conveyor"** (transports items)
   - Click **"Sink"** (collects items)

3. **Arrange in 3D:**
   - Click any object to select
   - Use **Right panel** to change Position
   - Arrange: Source → Conveyor → Sink

4. **Run Simulation:**
   - Click **Play ▶** button (top center)
   - Watch items flow!
   - Click **KPIs** to see analytics

5. **Save:**
   - Click **Save** (top left)
   - Project auto-saves every 30 seconds

---

## Common Tasks

### Add Environment

```
1. Switch to "Environment" tab
2. Click "Wall Segment"
3. Position using properties panel
4. Add doors, windows, stairs
5. Build your facility!
```

### Add Actors

```
1. Switch to "Actors" tab
2. Click "Operator" or "Forklift"
3. Set waypoint paths (coming soon)
4. Configure speed
5. Run simulation to see motion
```

### Export Video

```
1. Run simulation
2. Click "Export" dropdown (top right)
3. Select "Export Video (1080p)"
4. Video captures simulation
```

---

## Controls Reference

### 3D Viewport
- **Rotate:** Left-click + drag
- **Pan:** Right-click + drag
- **Zoom:** Scroll wheel

### Keyboard
- **Space:** Play/Pause (coming soon)
- **Delete:** Delete selected
- **Ctrl+S:** Save

---

## Troubleshooting

### Backend won't start
```bash
# Check PostgreSQL is running
sudo systemctl status postgresql

# Check port 3001 is free
lsof -i :3001
```

### Frontend won't start
```bash
# Clear cache
rm -rf node_modules
npm install
```

### Can't connect to database
```bash
# Test connection
psql -d metamech_simulation -c "SELECT 1"

# Check .env has correct credentials
cat backend/.env
```

---

## Next Steps

1. ✅ **Read README.md** for full documentation
2. ✅ **Try different modules** (spiral, lifter, router)
3. ✅ **Build complex layouts** with environment kit
4. ✅ **Analyze KPIs** to optimize throughput
5. ✅ **Export videos** of your simulations

---

## Need Help?

- **Full Docs:** See README.md
- **API Reference:** See API.md
- **Deployment:** See DEPLOYMENT.md
- **Development:** See DEVELOPMENT.md

---

## Example Project Ideas

### Conveyor Warehouse
```
- 3 Sources (different rates)
- Multiple conveyors
- 2 Buffers
- 2 Process machines
- Router to 2 sinks
- Pallet racks for storage
- Forklift paths
```

### Manufacturing Line
```
- 1 Source
- 5 Process machines in sequence
- Buffers between stations
- Pick & place robot
- Palletizer at end
- Operator supervision
- Complete building shell
```

### Multi-Level Facility
```
- Ground floor production
- Spiral conveyor to level 2
- Vertical lifter for pallets
- Transfer bridges between lines
- Storage racks on both levels
- Stairs for operator access
```

---

**You're Ready to Build!** 🚀

Happy Simulating!

**MetaMech Simulation Studio**  
*The Future of Industrial Simulation*
