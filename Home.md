docs/detailed_documentation.md

```markdown
# Detailed Documentation

## Overview

MotionMetricsVision is an advanced object tracking and motion analysis system. This document provides detailed information about the project's components, configuration options, and usage.

## Components

### 1. config.py
The `config.py` file contains configuration parameters for tracking and analysis. You can adjust these parameters to fit your specific needs.

### 2. main.py
The `main.py` file is the main entry point of the application. It initializes the `ObjectTracker` and `VideoCapture` objects and starts the tracking and visualization process.

### 3. object_tracker.py
The `object_tracker.py` file implements the object tracking and motion analysis logic. It includes methods for initializing trackers, updating trackers, calculating motion parameters, and displaying data on frames.

### 4. video_capture.py
The `video_capture.py` file handles video capture and processing. It includes methods for capturing frames, processing frames, and running the main capture loop.

### 5. test/
The `test/` directory contains unit tests for the various components. These tests ensure that the different parts of the project work as expected.

## Configuration

You can adjust the following parameters in the `config.py` file:

- `PIXELS_TO_INCHES`: Conversion factor from pixels to inches.
- `PIXELS_TO_FEET`: Conversion factor from pixels to feet.
- `MAX_FRAMES_TO_TRACK`: Maximum number of frames to track.
- `MIN_AREA`: Minimum area of the object to track.
- `MAX_FAILURES`: Maximum consecutive failures before removing a tracker.
- `LOWER_WHITE` and `UPPER_WHITE`: HSV color range for detecting white objects.
- `KERNEL_SIZE`: Kernel size for morphological operations.
- `GAUSSIAN_BLUR_KERNEL_SIZE`: Kernel size for Gaussian blur.
- `CONTOUR_MIN_AREA` and `CONTOUR_MAX_AREA`: Contour area filter range.
- `PLOT_UPDATE_INTERVAL`: Interval in milliseconds for updating plots.
- `FRAME_WIDTH_INCHES` and `FRAME_HEIGHT_INCHES`: Frame dimensions for calibration.
- `MOTION_THRESHOLD_PIXELS`: Threshold for detecting motion in pixels.

### Example Configuration

# config.py

# Constants for unit conversion
PIXELS_TO_INCHES = 0.026458333
PIXELS_TO_FEET = PIXELS_TO_INCHES / 12  # 12 inches in a foot

# Tracker configuration
MAX_FRAMES_TO_TRACK = 30
MIN_AREA = 500
MAX_FAILURES = 10

# HSV color range for detecting white objects
LOWER_WHITE = [0, 0, 150]
UPPER_WHITE = [180, 50, 255]

# Morphological operations kernel size
KERNEL_SIZE = (5, 5)

# Gaussian blur kernel size
GAUSSIAN_BLUR_KERNEL_SIZE = (5, 5)

# Contour area filter range
CONTOUR_MIN_AREA = 100  # Minimum area to be considered a valid contour
CONTOUR_MAX_AREA = 1000  # Maximum area to be considered a valid contour

# Plot configuration
PLOT_UPDATE_INTERVAL = 50  # Interval in milliseconds for updating plots

# Calibration configuration
FRAME_WIDTH_INCHES = 48  # Frame width in inches for calibration
FRAME_HEIGHT_INCHES = 45  # Frame height in inches for calibration

# Motion detection thresholds
MOTION_THRESHOLD_PIXELS = 1.0  # Threshold for detecting motion in pixels
```

## Usage

### Running the Application

To run the application, execute the `main.py` script:

```sh
python main.py
```

This will start the video capture, object tracking, and real-time visualization.

### Running Unit Tests

To run the unit tests, you can use the `unittest` framework. Simply execute the test files:

```sh
python -m unittest test/test_object_tracker.py
python -m unittest test/test_video_capture.py
python -m unittest test/test_main.py
```

## Contributions

Contributions are welcome! Please fork the repository and use a feature branch. Pull requests are warmly welcome.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a pull request

### Contribution Guidelines

- Ensure that your code follows the existing coding style.
- Write unit tests for any new features or bug fixes.
- Update the documentation as needed.

## License

This project is licensed under the MIT License - see the [LICENSE](../LICENSE) file for details.

## Acknowledgements

- The OpenCV team for their powerful computer vision library.
- The Matplotlib community for their versatile plotting library.

### Further Reading

- [OpenCV Documentation](https://docs.opencv.org/)
- [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)

```
