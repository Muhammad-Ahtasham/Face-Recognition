# Face Recognition System

A real-time face recognition system built with Python using OpenCV and face_recognition libraries. This project can be used for surveillance, attendance tracking, or access control systems.

## Features

- **Real-time Face Recognition**: Detects and recognizes faces in real-time using webcam
- **Multiple Face Support**: Can recognize multiple faces simultaneously
- **Unknown Face Detection**: Clearly identifies unknown faces with visual indicators
- **High Accuracy**: Uses advanced face encoding with configurable similarity threshold (0.50)
- **Easy Setup**: Simple configuration with face images in a dedicated directory

## Installation

### Prerequisites

- Python 3.6 or higher
- OpenCV
- face_recognition library
- dlib with CUDA support (optional for better performance)

### Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Muhammad-Ahtasham/Face-Recognition.git
   cd Face-Recognition
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Install dlib (if not included in requirements):**
   ```bash
   pip install dlib
   ```

## Usage

### Adding Known Faces

1. Place face images in the `known_faces/` directory
2. Name the files with the person's name (e.g., `John_Doe.jpg`)
3. Supported formats: JPEG, JPG, PNG

### Running the Application

```bash
python main.py
```

### Controls
- Press `q` to quit the application
- The application will open a webcam window showing real-time recognition

## Project Structure

```
Face_Recognition/
├── main.py              # Main application script
├── requirements.txt     # Python dependencies
├── README.md           # This file
└── known_faces/        # Directory containing known face images
    ├── Abdullah.jpeg
    ├── Danish.jpeg
    ├── Elon Musk.jpg
    └── Hassan.jpg
```

## How It Works

1. **Face Encoding**: The system loads all images from the `known_faces/` directory and creates face encodings using the face_recognition library
2. **Real-time Detection**: Uses OpenCV to capture video from the webcam
3. **Face Recognition**: Compares detected faces with known encodings using a similarity threshold of 0.50
4. **Visual Feedback**: 
   - Green box and name for recognized faces
   - Blue box with "unknown" label for unrecognized faces

## Configuration

### Similarity Threshold
The recognition threshold is set to 0.50 in `main.py`. Lower values make recognition more strict, higher values more lenient.

```python
matches = face_recognition.compare_faces(encodeListKnown, encodeFace, 0.50)
```

### Face Detection Settings
- `number_of_times_to_upsample=8`: Increases detection accuracy but may slow performance
- `num_jitters=1`: Number of times to re-sample for better encoding
- `model='large'`: Uses the more accurate large model for face encoding

## Performance Optimization

For better performance:
- Reduce `number_of_times_to_upsample` if detection is too slow
- Use smaller images in the `known_faces/` directory
- Consider using a faster face detection model
- Ensure proper lighting conditions for better recognition accuracy

## Applications

This system can be adapted for:
- **Employee Attendance**: Track employee check-in/check-out times
- **Security Systems**: Monitor restricted areas and alert on unknown individuals
- **Smart Access Control**: Grant access based on facial recognition
- **Visitor Management**: Log and identify visitors automatically

## Dependencies

- `numpy==1.23.5`: Numerical computing
- `opencv-python`: Computer vision and image processing
- `face_recognition`: Face recognition library
- `dlib`: Machine learning library for face detection

## Troubleshooting

### Common Issues

1. **Import Error**: Ensure all dependencies are installed correctly
2. **Webcam Not Found**: Check camera permissions and connections
3. **Poor Recognition**: Ensure good lighting and clear face images
4. **Performance Issues**: Reduce image resolution or detection settings

### Face Image Requirements

- Clear, front-facing photos
- Good lighting conditions
- Minimal occlusions (glasses, hats, etc.)
- High resolution (recommended: 300x300 pixels or higher)

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Contact

For questions or support, please open an issue in the GitHub repository.

---

**Note**: This is a demonstration project. For production use, consider implementing additional security measures and privacy protections.