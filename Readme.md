# 🎮 Subway Surfers Control Using Body Gestures (Pose Detection)

This project demonstrates a **real-time Human–Computer Interaction (HCI)** system where the game **Subway Surfers** is controlled using **body gestures** captured through a webcam.

Using **MediaPipe Pose**, **OpenCV**, and **PyAutoGUI**, the system detects human pose landmarks, interprets body movements, and converts them into **keyboard inputs** to control the game character.

---

## 📌 Features
- Real-time pose detection using webcam
- Gesture-based game start using hand-joining
- Left / Right lane control using body position
- Jump and Crouch using upper-body posture
- Keyboard control using PyAutoGUI
- FPS counter and visual feedback

---

## 🛠️ Technologies Used
- Python
- OpenCV
- MediaPipe
- PyAutoGUI

---

## 📁 Project Structure
Subway Surfers/
│
├── pose_utils.py # Pose detection logic
├── gesture_utils.py # Gesture detection functions
├── main.py # Final application (game controller)
├── requirements.txt
└── README.md


---

## 🚀 Setup Instructions

### 1. Open the Project Folder
Open **Command Prompt (CMD)** and navigate to the project directory:

```cmd
cd "C:\Users\DELL\Documents\Subway Surfers"
venv\Scripts\activate
python main.py

2. Open the Subway Surfers browser and click on it or hover the mouse over it to make it the active windown

3. Make sure that first the cmd and namedWindow is in full screen to rightly find the middle vertical line


