# AI Bus Monitoring System

## Project Overview
An intelligent bus monitoring system that uses AI/ML (YOLO) for people counting, occupancy detection, and safety monitoring in student buses.

## Features
- **Real-time People Counting**: Uses YOLOv8 for detecting and counting passengers
- **Safety Monitoring**: Detects unsafe behaviors (standing on steps, engine area crowding, etc.)
- **Dashboard**: Web interface for monitoring bus status and alerts
- **HOD Dashboard**: Advanced analytics for administrators (overcapacity alerts, stop mismatches)
- **Database Logging**: SQLite database for storing logs and alerts
- **Mock Data**: Simulated data for testing without real hardware

## Project Structure
```
ai_bus_system/
├── app.py                    # Flask backend (run: python app.py)
├── main.py                   # Camera & edge processing (run: python main.py)
├── config.py                 # Configuration settings
├── database.py               # Database manager (SQLite)
├── ai_models.py              # AI models (YOLO for people counting)
├── utils.py                  # Utility functions
├── requirements.txt          # Python dependencies
├── mock_data.json            # Test data
├── templates/                # HTML templates
│   ├── base.html            # Base template
│   ├── index.html           # Main dashboard
│   ├── bus_detail.html      # Bus details page
│   └── hod_dashboard.html   # HOD dashboard
├── static/                   # Static files
│   ├── css/
│   │   └── style.css        # Styling
│   └── js/
│       └── dashboard.js     # Interactive features
└── captures/                 # Auto-generated folder for screenshots
```

## Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Step 1: Install Dependencies
```bash
cd ai_bus_system
pip install -r requirements.txt
```

**Note**: First run of YOLO will download the model (~100MB).

### Step 2: Run the Flask Web Dashboard
```bash
python app.py
```
Visit: http://localhost:5000

### Step 3: Run the Camera/Edge Processing (Optional)
In a separate terminal:
```bash
python main.py
```
- Press 'q' to quit
- Press 's' to capture a screenshot

## Usage

### Main Dashboard (http://localhost:5000)
- View all buses with real-time occupancy
- Monitor active alerts
- Click on individual buses for detailed information

### HOD Dashboard (http://localhost:5000/hod)
- View all alerts and their severity
- Check recent camera captures
- Monitor stop mismatches and anomalies

### API Endpoints
- `GET /api/buses` - Get all bus data
- `GET /api/alerts` - Get all alerts
- `GET /api/captures` - Get recent captures

## Configuration
Edit `config.py` to customize:
- `BUS_CAPACITY`: Max passengers per bus (default: 50)
- `NUM_BUSES`: Number of buses to monitor (default: 17)
- `CAPTURE_INTERVAL`: Screenshot interval in seconds (default: 5)
- `ALERT_THRESHOLD`: Alert sensitivity (default: 0.8)

## Database
- **Database File**: `bus_system.db`
- **Tables**: 
  - `bus_logs`: Occupancy data with screenshots
  - `alerts`: Safety and compliance alerts
  - `students`: Student records (simulated)
  - `boarding_logs`: Boarding and alighting logs

## Key Features Explanation

### People Counting (YOLOv8)
- Detects persons objects using YOLO trained on COCO dataset
- Works with USB cameras or IP cameras
- Real-time performance on edge devices

### Safety Detection
- Standing on steps detection
- Engine area overcrowding detection
- Improper seating detection
- Customizable alert thresholds

### Occupancy Management
- Real-time occupancy tracking
- Overcapacity alerts
- Historical logs stored in database

### Alerts System
- High (Red): Critical issues
- Medium (Yellow): Warnings
- Low (Green): Informational
- Alerts persisted in SQLite database

## Troubleshooting

### Package Installation Issues
```bash
# If pip install fails, try:
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt --no-cache-dir
```

### Port Already in Use
```bash
# If port 5000 is in use, modify app.py:
app.run(debug=True, host='0.0.0.0', port=5001)
```

### YOLO Model Download Issues
The model downloads automatically on first run. If it fails:
```bash
python -c "from ultralytics import YOLO; YOLO('yolov8n.pt')"
```

### Database Issues
```bash
# To reset database:
python -c "from database import init_db; init_db()"
```

## Performance Notes
- **Small Model (yolov8n)**: ~45 FPS on CPU, ~200+ FPS on GPU
- **Database**: SQLite supports thousands of logs efficiently
- **Web Dashboard**: Responsive, tested on Chrome, Firefox, Safari

## Next Steps for Production
1. Replace mock data with real RTSP camera feeds
2. Implement RFID scanning for student verification
3. Add GPS integration for real-time location tracking
4. Deploy to Raspberry Pi or edge computing device
5. Set up secure user authentication
6. Implement data encryption and secure API endpoints
7. Add mobile app for real-time notifications

## License
Educational project for smart bus safety monitoring

## Support
For issues or features, check the project documentation or configure settings in `config.py`
