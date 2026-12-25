# Pest Advisor

Flask web app for a camera-equipped insect trap in rice fields, built for my undergraduate thesis (Best in Thesis, LSPU). It detects and counts insects on yellow sticky-trap images with YOLOv8 and SAHI, and turns the counts into pest-management suggestions for farmers and agriculturists.

## How it works
- Images captured by the field traps ([insect-camera-trap-server](https://github.com/Gvtone/insect-camera-trap-server)) are run through `detect.py`
- It runs YOLOv8 through SAHI sliced inference (864 px tiles, 70% overlap), so small insects in large images are still found
- The app stores users, farms, devices, captures and predictions with Flask-SQLAlchemy, and charts insect counts per farm
- Suggestions cover which insecticide to use and when, based on how many insects are on the trap

## Why SAHI
Standard YOLO struggles with small objects in large images, and insects on a sticky trap are exactly that case. SAHI slices each image into overlapping tiles, runs detection per tile, then merges the results, which improved small-object detection over plain YOLOv8.

## Results
Evaluated across field trials in three rice paddies (Jasaan, San Juan, Patimbao), YOLOv8 + SAHI achieved 65.72% accuracy, 72.01% precision, 62.53% recall and a 65.72% F1-score, the strongest of five YOLO variants tested.

## Tech stack
Python, Flask, Flask-SQLAlchemy, Ultralytics YOLOv8, SAHI, OpenCV, PyTorch

## Running it
The trained weights aren't in the repo. Put them at `static/weight/best.pt`. Detection runs on `cuda:0`, so it needs an NVIDIA GPU.

    pip install -r requirements.txt
    python app.py

## Related repos
- [insect-camera-trap-server](https://github.com/Gvtone/insect-camera-trap-server): OrangePi field hardware and image capture
- [insect-trap-webpage](https://github.com/Gvtone/insect-trap-webpage): static front-end pages for the dashboard
