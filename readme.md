# Posture-Based Keypoint Detection and Posture Classification

This repository contains a lightweight re-implementation of a **OpenPose-inspired 2D keypoint detection system** built using **Keras**, integrating both image-based and real-time posture estimation. It predicts **body keypoints, computes PAFs (Part Affinity Fields)**, and infers coarse posture categories like **Straight**, **Hunchback**, and **Reclined** using geometric heuristics.

---

## Features

### ✅ Full-Body Keypoint Detection

* Uses a custom Keras model following the multi-stage architecture of OpenPose.
* Predicts:

  * **19 heatmap channels** (keypoint confidence maps).
  * **38 PAF channels** (body-part association fields).

### ✅ Image-Based Posture Estimation

* Accepts any input image.
* Detects 18 keypoints and overlays them.
* Classifies posture based on geometric relations:

  * Spine angle (ear–hip alignment)
  * Hand folding check
  * Kneeling detection

### ✅ Real-Time Posture Detection (Webcam)

* Runs the same pipeline on live webcam frames.
* Can visualize keypoints on each frame.

### ✅ Configurable Model Parameters

* Loads model hyperparameters from an external file via `configobj`.
* Supports scaling, thresholds, stride, padding behavior, etc.

### ✅ Utility Functions

* Image padding for stride alignment.
* Time performance logs.
* Point-angle and distance geometry utilities.

---

## Folder Structure

```
├── model/                    # Keras model weights and architecture
│   └── keras/model.h5
├── sample_images/            # Test input images
├── config                    # Configuration file containing pipeline params
├── config_reader.py          # Loads and parses config settings
├── model.py                  # Full model architecture (VGG + CPM stages)
├── posture_image.py          # Pipeline for image-based posture detection
├── posture_realtime.py       # Pipeline for real-time webcam posture detection
├── util.py                   # Padding utilities and helpers
└── README.md                 # Documentation
```

---

## System Requirements

### Minimum

* Python 3.7+ (Keras-compatible)
* 4GB RAM (image mode)

### Recommended

* 8GB+ RAM for smooth webcam inference
* NVIDIA GPU for higher FPS (optional)

---

## Installation

### 1. Clone the Repository

```
git clone <repository-url>
cd <repo>
```

### 2. Install Dependencies

```
pip install -r requirements.txt
```

Required major libraries:

* `opencv-python`
* `keras` / `tensorflow`
* `numpy`
* `configobj`
* `scipy`

---

## How It Works

### 1. Model Architecture

The model resembles the original OpenPose design:

* A **VGG-style feature extractor**.
* **6 refinement stages**, each predicting:

  * Part Affinity Fields (PAFs)
  * Heatmaps
* Results are progressively refined across stages.

### 2. Pipeline

1. Load and preprocess input.
2. Pad image to align with network stride.
3. Run forward pass to get heatmaps + PAFs.
4. Extract keypoints via local maxima.
5. Draw keypoints.
6. Apply heuristic posture classification.

---

## Running the Project

### Image Mode

```
python posture_image.py
```

* Change the input image path in the script if needed.
* Output: keypoint overlay + posture label.

### Real-Time Webcam Mode

```
python posture_realtime.py
```

* Press **'q'** to exit.
* FPS depends heavily on CPU/GPU.

---

## Posture Classification

The system classifies posture based on **angles between detected keypoints**.

### Categories

* **Straight (0)** – Balanced spine angle
* **Hunchback (1)** – Ear moves ahead of hip (smaller angle)
* **Reclined (-1)** – Ear moves behind hip (larger angle)

### Additional Checks

* **Hand Fold Detection**: Based on relative distances of wrist–elbow segments.
* **Kneeling Detection**: Based on hip–ankle angle thresholds.

---

## Key Scripts Explained

### `model.py`

Defines the neural network:

* VGG base
* Stage-1 blocks
* Multi-stage refinement (stage-T blocks)
* Separate training/testing model constructors

### `config_reader.py`

Loads numerical values from config:

* stride
* boxsize
* thresholds
* GPU device settings

### `posture_image.py`

* Loads image
* Runs model
* Produces keypoints
* Outputs posture class

### `posture_realtime.py`

* Opens webcam
* Runs same pipeline continuously
* Useful for live monitoring

### `util.py`

Provides:

* Dynamic stride-based padding
* Helper functions

---

## Notes

* Model weights (`model.h5`) must be placed in `./model/keras/`.
* Performance depends on CPU and resolution.
* Ear and hip must be visible (lateral view) for posture classification.

---

## Future Improvements

* Replace Keras with TensorFlow Lite for real-time acceleration.
* Extend model to support upper-body-only detection.
* Improve posture classification using ML-based classifiers.
* Integrate temporal smoothing for video.

---

## Author

Sneha Singh