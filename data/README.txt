YOLO11n ELECTRONIC COMPONENT DETECTION
======================================

1. PACKAGE CONTENTS
-------------------
predict.py          Python inference script
weights/best.pt     Trained YOLO11n model checkpoint
labels.txt          Class IDs and corresponding class names
sample_output.json  Ten genuine sample inference results
requirements.txt    Python dependencies
verification.json  Example inference verification result

2. MODEL INFORMATION
--------------------
Architecture: YOLO11n
Task: Object Detection
Number of Classes: 18
Inference Image Size: 320 x 320
Default Confidence Threshold: 0.25

3. CLASS LABELS
---------------
0  Battery
1  Capacitor
2  Diode
3  Fuse
4  IC
5  Inductor
6  LDR
7  LED
8  Photodiode
9  Potentiometer
10 Resistor
11 Speaker
12 Switch
13 Thermistor
14 Transformator
15 Transistor
16 Trimpot
17 Varco

4. INSTALLATION
---------------
Install Python 3.11, create a virtual environment, and install dependencies:

python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

5. RUN INFERENCE
----------------
Run the following command from this directory:

python predict.py --image "path\to\image.jpg"

Optional confidence threshold:

python predict.py --image "path\to\image.jpg" --conf 0.25

Save output to a specified JSON file:

python predict.py --image "path\to\image.jpg" --conf 0.25 --output result.json

6. OUTPUT FORMAT
----------------
The script prints predictions in JSON format and saves them to a JSON file.

Each detection contains:
- class_id: Numeric class identifier
- class_name: Predicted component name
- confidence: Detection confidence score
- bbox_xyxy: Bounding box coordinates [x1, y1, x2, y2]
  in pixels relative to the original image.

7. NOTES
--------
- The model checkpoint is included in weights/best.pt.
- Inference uses the Ultralytics YOLO framework.
- The Python model is the FP32 PyTorch checkpoint.
- Input images are processed at 320 x 320 for inference.
- Bounding box coordinates are reported in original image dimensions.
- This package is for Python-based inference, not direct ESP32 firmware deployment.
