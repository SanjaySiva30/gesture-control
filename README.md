🎥 Gesture Controlled Google Slides

Control your Google Slides presentation using simple hand gestures detected through your webcam. This project uses MediaPipe Hand Landmarker, OpenCV, and PyAutoGUI to recognize hand gestures and trigger slideshow keyboard shortcuts.

🚀 Features:

✋ Real-time hand tracking using MediaPipe
📷 Webcam-based gesture recognition
➡️ Next Slide
⬅️ Previous Slide
▶️ Start Presentation
❌ Exit Presentation
🟢 Live visualization of detected hand landmarks

🛠️ Tech Stack:

Python 3.x
OpenCV
MediaPipe Tasks API
PyAutoGUI

📂 Project Structure:

Gesture-Controlled-Google-Slides/
│
├── main.py                 # Main application
├── setup_models.py         # Downloads MediaPipe model
├── requirements.txt        # Project dependencies
├── .gitignore
├── models/
│   └── hand_landmarker.task
└── README.md

⚙️ Installation:

1. Clone the repository
git clone https://github.com/yourusername/gesture-controlled-google-slides.git

cd gesture-controlled-google-slides

2. Create a virtual environment (Recommended):

Windows

python -m venv venv
venv\Scripts\activate

macOS/Linux

python3 -m venv venv
source venv/bin/activate

3. Install dependencies:

pip install -r requirements.txt

4. Download the MediaPipe model:
   
python setup_models.py

▶️ Run the Project:

python main.py

A webcam window will open displaying the detected hand landmarks.

Press Q to quit the application.

✋ Gesture Controls:

Gesture                 Action
✊ Fist (0 fingers)  	Exit Presentation
✌️ 2 Fingers         	Start Presentation
🤟 3 Fingers          	Previous Slide
🖐️ 4 Fingers          	Next Slide

The application uses a 1.5-second cooldown between gesture detections to avoid repeated key presses.

📋 Requirements:

Python 3.9+
Webcam
Internet connection (first run only to download the model)

Dependencies:

MediaPipe
OpenCV
PyAutoGUI

See requirements.txt for exact versions.

🎯 How It Works:

1.Captures video from the webcam.
2.Detects a single hand using MediaPipe Hand Landmarker.
3.Identifies which fingers are raised.
4.Counts the number of raised fingers.
5.Maps the finger count to slideshow keyboard shortcuts using PyAutoGUI.
6.Executes the corresponding presentation action.

📌 Keyboard Shortcuts Used:

Action	              Keyboard Shortcut
Next Slide    	      Right Arrow
Previous Slide	      Left Arrow
Start Presentation	  Command + Enter*
Exit Presentation    	Esc

🔮 Future Improvements:

Support multiple presentation software (PowerPoint, Keynote, LibreOffice Impress)
Custom gesture configuration
On-screen gesture guide
Dynamic gesture recognition using machine learning
Volume and media controls
Mouse cursor control
Cross-platform keyboard shortcut support

📄 License:

This project is licensed under the MIT License.

🙌 Acknowledgements:
Google MediaPipe
OpenCV
PyAutoGUI
