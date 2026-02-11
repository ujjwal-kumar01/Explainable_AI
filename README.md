# Pneumonia Detection Web Application

A modern web application for pneumonia detection using deep learning with explainable AI visualization.

## Features

- **AI-Powered Detection**: Uses a trained CNN model to detect pneumonia in chest X-ray images
- **Explainable AI**: Provides Grad-CAM heatmaps showing which areas of the image influenced the AI's decision
- **Modern UI**: Beautiful, responsive web interface with drag-and-drop functionality
- **Real-time Analysis**: Instant predictions with confidence scores
- **Multiple Visualizations**: Original image, heatmap, and overlay views

## Installation

1. **Install Python Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Ensure Model File**: Make sure `pneumonia_classifier_cnn.h5` is in the project directory

## Usage

1. **Start the Application**:
   ```bash
   python app.py
   ```

2. **Access the Web Interface**:
   - Open your browser and go to `http://localhost:5000`
   - Upload a chest X-ray image (JPG, PNG, or DICOM format)
   - Click "Analyze Image" to get predictions
   - View the results with explainable AI heatmaps

## How It Works

1. **Image Upload**: Users can drag and drop or click to upload chest X-ray images
2. **Preprocessing**: Images are automatically resized and normalized for the CNN model
3. **Prediction**: The trained CNN model analyzes the image and provides a confidence score
4. **Explainable AI**: Grad-CAM algorithm generates heatmaps showing important regions
5. **Visualization**: Results are displayed with original image, heatmap, and overlay views

## Technical Details

- **Framework**: Flask web application
- **AI Model**: Convolutional Neural Network (CNN) for pneumonia detection
- **Explainable AI**: Grad-CAM (Gradient-weighted Class Activation Mapping)
- **Image Processing**: OpenCV and PIL for image manipulation
- **Visualization**: Matplotlib for heatmap generation

## File Structure

```
├── app.py                          # Main Flask application
├── templates/
│   └── index.html                  # Web interface template
├── pneumonia_classifier_cnn.h5     # Trained CNN model
├── requirements.txt                # Python dependencies
└── README.md                       # This file
```

## API Endpoints

- `GET /`: Main web interface
- `POST /predict`: Image prediction endpoint
- `GET /health`: Health check endpoint

## Requirements

- Python 3.8+
- TensorFlow 2.13+
- Flask 2.3+
- OpenCV 4.8+
- Pillow 10.0+

## Troubleshooting

1. **Model Loading Issues**: Ensure `pneumonia_classifier_cnn.h5` exists and is accessible
2. **Memory Issues**: Large images may require more RAM; consider resizing before upload
3. **Dependencies**: Make sure all packages in `requirements.txt` are installed correctly

## Security Note

This application is designed for educational and research purposes. For production use, consider adding:
- Input validation and sanitization
- Rate limiting
- Authentication and authorization
- HTTPS encryption
- Error logging and monitoring



