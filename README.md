# Real-Time Face Detection using OpenCV



[Image of face detection]


This is a simple, real-time face detection application built with Python and OpenCV. It uses a Haar Cascade classifier to identify and draw rectangles around faces captured by a webcam.

## ✨ Features

* **Real-time face detection:** Detects faces in a live video stream from your webcam.
* **Haar Cascade Classifier:** Utilizes the pre-trained `haarcascade_frontalface_default.xml` model for efficient and accurate face recognition.
* **Simple and lightweight:** A single Python script (`main.py`) handles all the logic.

## ⚙️ Technologies Used

* **Python:** The core language for the application.
* **OpenCV (`cv2`):** A powerful library for computer vision tasks, used here to access the webcam feed and apply the face detection model.
* **Haar Cascade Classifiers:** An effective object detection method used to identify frontal faces.

## 🚀 Getting Started

### Prerequisites

You need Python 3.x installed on your system.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/your-repo-name.git](https://github.com/YOUR_USERNAME/your-repo-name.git)
    cd your-repo-name
    ```

2.  **Install the necessary dependencies:**
    The only required library is OpenCV. You can install it using pip:
    ```bash
    pip install opencv-python
    ```

### Usage

1.  **Ensure you have the classifier file:**
    Make sure the `haarcascade_frontalface_default.xml` file is in the same directory as your `main.py` script.

2.  **Run the application:**
    ```bash
    python main.py
    ```

3.  **Viewing the output:**
    A window will open showing the live feed from your webcam. Rectangles will be drawn around any detected faces.
    To stop the application, press the `q` key.

## 📄 License

This project is licensed under the MIT License - see the `LICENSE` file for details.

## 🤝 Contribution

Feel free to open issues or submit pull requests to improve the project.

---

**Note:** The accuracy of the face detection depends on lighting conditions and camera quality. This project is a great starting point for more complex computer vision tasks.