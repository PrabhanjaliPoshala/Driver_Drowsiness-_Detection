# Driver Drowsiness Detection System

## 📌 Project Overview

This project is a **Real-Time Driver Drowsiness Detection System** that monitors a driver's eye movements and facial features to detect fatigue and drowsiness. When drowsiness is detected, the system triggers an alert and can send an emergency SMS after 5 minutes of continuous drowsiness.

## 🚀 Features

- Real-time face and eye detection using MediaPipe
- Eye Aspect Ratio (EAR) based drowsiness detection
- Mouth Aspect Ratio (MAR) based yawn detection
- Head tilt detection
- Audio alert system when drowsiness is detected
- Emergency SMS notification after 5 minutes of continuous drowsiness
- Real-time calibration for personalized yawn detection
- Works with a webcam in real-time

## 🛠 Technologies Used

- **Python** - Main programming language
- **OpenCV** - Computer vision library
- **MediaPipe** - Face detection and landmarks
- **NumPy** - Numerical computations
- **Pygame** - Audio alert playback
- **Twilio** - SMS notifications

## 📂 Project Structure

`
Driver_Drowsiness_Detection/
├── drowsiness_proto.py
├── alert.wav
├── requirements.txt
├── README.md
└── drowsiness_log_*.csv (Historical logs)
`

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.7 or higher
- Webcam (built-in or external)
- Internet connection (for SMS notifications)

### Step 1: Clone the repository

\\\ash
git clone https://github.com/PrabhanjaliPoshala/Driver_Drowsiness-_Detection.git
cd Driver_Drowsiness-_Detection
\\\

### Step 2: Create a virtual environment (Optional but recommended)

**On Windows:**
\\\ash
python -m venv venv
venv\Scripts\activate
\\\

**On macOS/Linux:**
\\\ash
python3 -m venv venv
source venv/bin/activate
\\\

### Step 3: Install required dependencies

\\\ash
pip install -r requirements.txt
\\\

### Step 4: Setup Twilio (Optional - for SMS alerts)

To enable emergency SMS notifications, set your Twilio credentials as environment variables:

**On Windows (PowerShell):**
\\\powershell
\='your_account_sid'
\='your_auth_token'
\='your_twilio_number'
\\\

**On macOS/Linux:**
\\\ash
export TWILIO_ACCOUNT_SID='your_account_sid'
export TWILIO_AUTH_TOKEN='your_auth_token'
export TWILIO_PHONE_NUMBER='your_twilio_number'
\\\

## ▶️ How to Run the Project

\\\ash
python drowsiness_proto.py
\\\

### Controls

- Press **'q'** to quit the application

## 📋 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| opencv-python | 4.8.1.78 | Computer vision tasks |
| mediapipe | 0.10.8 | Face detection & landmarks |
| numpy | 1.24.3 | Numerical computations |
| pygame | 2.5.2 | Audio playback |
| twilio | 8.11.0 | SMS notifications |

## 🎯 Applications

- Road safety systems
- Smart vehicles
- Driver monitoring systems
- Research in computer vision and AI
- Insurance telematics

## 📊 How It Works

1. **Face Detection**: Uses MediaPipe to detect face and landmarks
2. **Eye Analysis**: Calculates Eye Aspect Ratio (EAR) to detect eye closure
3. **Yawn Detection**: Uses Mouth Aspect Ratio (MAR) to detect yawning
4. **Head Tilt Detection**: Analyzes head orientation
5. **Alert System**: Triggers audio alarm when drowsiness is detected
6. **Emergency SMS**: Sends SMS after 5 minutes of continuous drowsiness

## ⚠️ System Requirements

- RAM: Minimum 2GB
- Processor: Dual-core or better
- Camera: 480p or higher resolution recommended
- OS: Windows, macOS, or Linux

## 📝 Troubleshooting

### Issue: Camera not detected
- Ensure your webcam is connected and not in use by another application
- Check camera permissions in your OS settings

### Issue: Slow performance
- Reduce video resolution
- Close other applications consuming CPU
- Use a faster processor

### Issue: SMS not sending
- Verify Twilio credentials are set correctly
- Check internet connection
- Ensure Twilio account has sufficient balance

## 👩‍💻 Author

**Poshala Prabhanjali**  
B.Tech CSE (AIML) | Institute of Aeronautical Engineering

## 📄 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## 📞 Contact

For questions or suggestions, please reach out via GitHub issues.
