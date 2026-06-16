# 👤 Face Recognition System using Face Encodings

## 📌 Overview
This project is a simple Face Recognition system built using the `face_recognition` library in Python. It detects faces from images, converts them into numerical encodings, and then matches them with test images to identify the person.

In this implementation, the system is trained using images of a single person ("Priyam") and tested on unseen images.

---

## ⚙️ How It Works

The project has two main parts:

### 1. Encoding Known Faces
- Loads images from `/content/PriyamPics`
- Detects faces in each image
- Converts faces into 128-dimensional encodings
- Stores all encodings in a list (`known_encodings`)
- Assigns label `"Priyam"` to all encodings

---

### 2. Face Recognition on Test Images
- Loads images from `/content/TestPics`
- Extracts face encodings from each test image
- Compares test encodings with known encodings
- Uses:
  - `face_recognition.compare_faces()`
  - `face_recognition.face_distance()`
- Finds best match using minimum distance
- Displays:
  - Predicted name
  - Confidence score

---

## 🧠 Tech Stack
- Python
- face_recognition (dlib-based library)
- NumPy
- OS module

---

Key Concepts
✔ Face Encoding

Each face is converted into a 128-dimensional vector representing unique facial features.

✔ Face Distance

Measures similarity between two faces (lower = more similar).

✔ Tolerance
Used in compare_faces() to decide matching strictness (0.45 used here for better accuracy).

Requirements
pip install face_recognition numpy

📈 Features
Face detection from images
Encoding-based recognition system
Confidence score output
Handles cases where no face is detected

⚠️ Limitations
Works best with clear frontal face images
Currently supports only one known identity ("Priyam")
Performance depends on image quality

🚀 Future Improvements
Multi-person face recognition
Real-time webcam detection
Web deployment using Flask or Streamlit
Database-based face storage system

👨‍💻 Author
Priyam Tyagi
