# Small Object Detection Using YOLOv8: Baseline vs Fine-Tuned

## Full Project Drive Link
**[Watch the Project Link Here](https://drive.google.com/drive/folders/1DdIsp-4TSJnCVSaHHlg2BpkNin8vWXCc?usp=sharing
)**

## Code File Link
**[Watch the Code Book Here](https://drive.google.com/file/d/18jg_jndxubhvycwBa71-WieF0f5ZLdDe/view?usp=drive_link
)**
---

## 1. Project Overview

Small object detection is a challenging task in computer vision, especially when objects are captured from a drone at a high altitude. Objects such as pedestrians, cars, and motorbikes occupy very few pixels, making them difficult for object detection models to recognize accurately.

This project investigates whether fine-tuning a pretrained **YOLOv8s** model on the **VisDrone2019-DET dataset** improves small object detection in aerial images.

Two models are trained and evaluated on exactly the same test images:

- **Baseline Model:** Original YOLOv8s pretrained on the COCO dataset.
- **Fine-Tuned Model:** YOLOv8s further trained on the VisDrone dataset.

The main objective is to compare their detection accuracy, recall, precision, inference speed, and ability to detect objects of different sizes.

## 2. Demo Video

A demonstration video is available here:

**[Watch the Project Demo on Google Drive](https://drive.google.com/file/d/15trwDOJJz87RzFcNfUjTiF-YQVSW_ALh/view?usp=drive_link
)**

The demo shows the fine-tuned model performing object detection on drone or traffic footage.

## 3. Results at a Glance

Fine-tuning significantly improved the model's detection performance without increasing inference time.

### Overall Performance Comparison

| Metric | Baseline | Fine-Tuned | Improvement |
|---|---:|---:|---:|
| Precision | 0.289 | 0.542 | +0.253 |
| Recall | 0.117 | 0.376 | +0.259 |
| mAP@0.5 | 0.113 | 0.385 | +0.272 |
| mAP@0.5:0.95 | 0.062 | 0.227 | +0.165 |
| Inference Time (ms/image) | 6.47 | 6.37 | Approximately same |
| FPS | 109.1 | 112.2 | Approximately same |

**Key finding:** The fine-tuned model achieved approximately **3.4 times higher mAP@0.5** compared with the baseline model.

### Small Object Detection Performance

One of the main goals of this project was to improve the detection of small objects.

| Object Size | Baseline Recall | Fine-Tuned Recall |
|---|---:|---:|
| Small (< 32 × 32 pixels) | 3.3% | 31.6% |
| Medium | 27.9% | 78.5% |
| Large (> 96 × 96 pixels) | 49.9% | 85.8% |

The fine-tuned model detected almost **10 times more small objects** than the baseline model.

### Evaluation Environment

- Dataset: VisDrone2019-DET test-dev
- Test Images: 1,610
- Evaluated Classes: 6 common classes
- GPU: NVIDIA Tesla T4
- Batch Size: 1
- Image Size: 640 × 640

Both models were evaluated under the same conditions.

---

## 4. Baseline vs Fine-Tuned Model

The project compares the original COCO-pretrained YOLOv8s model with the model trained further on VisDrone.

| Configuration | Baseline | Fine-Tuned |
|---|---|---|
| Architecture | YOLOv8s | YOLOv8s |
| Weights | yolov8s.pt | best.pt |
| Pretraining | COCO | COCO |
| Additional Training | None | VisDrone |
| Input Image Size | 640 | 640 |

### Sample Detection Results

The project includes visual comparisons of ground-truth annotations, baseline predictions, and fine-tuned predictions.

**Comparison layout:**

- **Left:** Ground Truth
- **Middle:** Baseline YOLOv8s
- **Right:** Fine-Tuned YOLOv8s

These visual results demonstrate how fine-tuning improves the detection of objects in crowded aerial scenes.

---

## 5. Dataset

### VisDrone2019-DET

The project uses the **VisDrone2019-DET dataset**, which contains drone-captured images of urban environments.

It includes 10 object categories:

1. Pedestrian
2. People
3. Bicycle
4. Car
5. Van
6. Truck
7. Tricycle
8. Awning-tricycle
9. Bus
10. Motor

### Dataset Sources

- [Kaggle – VisDrone Dataset](https://www.kaggle.com/datasets/banuprasadb/visdrone-dataset)
- [Official VisDrone GitHub Repository](https://github.com/VisDrone/VisDrone-Dataset)

The dataset is not included in this repository because of its large file size.

### Dataset Splits

| Split | Folder | Images | Objects | Purpose |
|---|---|---:|---:|---|
| Training | VisDrone2019-DET-train | 6,471 | 343,204 | Model training |
| Validation | VisDrone2019-DET-val | 548 | 38,759 | Model selection |
| Testing | VisDrone2019-DET-test-dev | 1,610 | 75,102 | Final evaluation |

The test-challenge split was not used because it does not contain publicly available ground-truth labels for this evaluation.

**Important:** The test set was never used during training or model selection. Both models were evaluated on the same test images.

Approximately **67.7% of the test objects are small**, making this a challenging object detection task.

---

## 6. Data Preprocessing

The original VisDrone annotations were converted into YOLO-compatible format.

### Annotation Conversion

Original VisDrone annotations contain the following fields:

`x, y, w, h, score, category, truncation, occlusion`

These annotations were converted into YOLO format:

`class_id, center_x, center_y, width, height`

All bounding box coordinates were normalized between 0 and 1.

### Class Handling

- Ignored regions with score 0 were removed.
- The `others` category (category 11) was excluded.
- Categories 1–10 were converted into class IDs 0–9.

### Data Augmentation

YOLOv8 default training augmentations were used, including:

- Mosaic augmentation
- Color transformations
- Horizontal flipping
- Image scaling

Mosaic augmentation was disabled during the final 10 training epochs.

### Fair Class Comparison

The baseline model was pretrained on COCO, while the fine-tuned model was trained on VisDrone.

To ensure a fair comparison, evaluation was restricted to six common object classes.

| Common Class | VisDrone Categories | COCO Category |
|---|---|---|
| Person | Pedestrian + People | Person |
| Bicycle | Bicycle | Bicycle |
| Car | Car + Van | Car |
| Truck | Truck | Truck |
| Bus | Bus | Bus |
| Motorcycle | Motor | Motorcycle |

This mapping allows both models to be evaluated using the same six-class evaluation setup.

---

## 7. Model Training Configuration

The YOLOv8s model was fine-tuned using the VisDrone training dataset.

### Training Parameters

| Parameter | Value |
|---|---|
| Model | YOLOv8s |
| Parameters | 11.1 Million |
| Epochs | 30 |
| Batch Size | 16 |
| Image Size | 640 × 640 |
| Optimizer | SGD |
| Learning Rate | 0.01 |
| Momentum | 0.937 |
| Weight Decay | 0.0005 |
| Warm-up Epochs | 3 |
| Random Seed | 42 |
| Deterministic Training | True |
| Training Hardware | Tesla T4 GPU |
| Training Time | Approximately 1.15 Hours |

The complete training configuration is available in:

`training_config.yaml`

### Training Curves

The repository contains training and validation loss curves along with mAP graphs showing model performance across epochs.

These graphs help visualize how the model learned during training.

---

## 8. Evaluation Methodology

Both models were evaluated using identical evaluation settings.

| Parameter | Value |
|---|---|
| Dataset | VisDrone test-dev |
| Image Size | 640 |
| Confidence Threshold | 0.001 |
| NMS IoU Threshold | 0.7 |
| Maximum Detections | 300 per image |
| Evaluated Classes | 6 common classes |

The evaluation includes:

- Precision
- Recall
- Mean Average Precision at IoU 0.5 (mAP@0.5)
- Mean Average Precision at IoU 0.5:0.95 (mAP@0.5:0.95)
- Inference Time
- Frames Per Second (FPS)
- Recall across different object sizes

Inference speed was measured using a Tesla T4 GPU with batch size 1.

---

## 9. Main Findings

The experimental results show that fine-tuning YOLOv8s on drone images substantially improves object detection performance.

### 9.1 Improved Small Object Detection

Small object recall increased from 3.3% to 31.6%.

This demonstrates that training on aerial images helps the model recognize objects that occupy fewer pixels.

### 9.2 Better Precision and Recall

Both precision and recall improved significantly.

The baseline model struggled to identify objects in aerial images, while the fine-tuned model detected considerably more objects.

### 9.3 No Significant Speed Reduction

Inference time remained almost unchanged:

- Baseline: 6.47 ms/image
- Fine-Tuned: 6.37 ms/image

This shows that the accuracy improvements were achieved without sacrificing inference speed.

### 9.4 False Positive Analysis

At a confidence threshold of 0.25:

| Measurement | Baseline | Fine-Tuned |
|---|---:|---:|
| False Positives | 3,360 | 14,645 |
| Correct Detections | 8,782 | 34,621 |

Although the fine-tuned model produced more false positives, the number of correct detections also increased substantially.

Its precision remained approximately 70% at this confidence threshold.

Most false positives had relatively low confidence scores.

### 9.5 Performance in Crowded Scenes

The mAP@0.5 on the busiest 25% of test images improved:

- Baseline: 0.115
- Fine-Tuned: 0.376

This indicates that fine-tuning also helped the model perform better in crowded aerial environments.

---

## 10. Limitations and Future Improvements

Although fine-tuning improved detection performance, some challenges remain.

### Limitations

- Approximately 68% of small objects are still missed.
- Person and bicycle detection remain relatively weak.
- Crowded scenes and overlapping objects continue to create detection challenges.
- Validation mAP was still increasing at epoch 30, suggesting that additional training could improve performance.

### Future Improvements

Possible improvements include:

1. Increasing the number of training epochs.
2. Experimenting with larger input image sizes, such as 960 or 1280.
3. Applying additional small-object-specific augmentation techniques.
4. Improving detection performance for pedestrians and bicycles.
5. Experimenting with larger YOLO architectures.
6. Investigating techniques for reducing false positives.

---

## 11. Environment and Dependencies

The project was developed and executed using Google Colab.

### Software and Hardware

| Component | Version / Configuration |
|---|---|
| Platform | Google Colab |
| GPU | NVIDIA Tesla T4 (15 GB) |
| Python | 3.13.18 |
| PyTorch | 2.14.1 |
| CUDA | 13.0 |
| Ultralytics | 8.4.249 |
| NumPy | 2.4.6 |
| Pandas | 2.2.3 |
| OpenCV | 4.14.0 |
| Matplotlib | Installed |
| Pillow | Installed |

### Installation

Install the main dependency using:

```bash
pip install ultralytics==8.4.249
```

---

## 12. How to Reproduce the Project

Follow these steps to reproduce the experiments.

### Step 1: Download the Dataset

Download the VisDrone dataset from:

[Kaggle – VisDrone Dataset](https://www.kaggle.com/datasets/banuprasadb/visdrone-dataset)

Upload the downloaded ZIP file to your Google Drive.

### Step 2: Open the Notebook

Open:

`CV_Assignment2_YOLOv8_VisDrone.ipynb`

Use Google Colab to execute the notebook.

### Step 3: Configure the Runtime

In Google Colab:

1. Open Runtime.
2. Select Change runtime type.
3. Choose T4 GPU.
4. Save the settings.

### Step 4: Configure Dataset Paths

In Cell 3, configure:

- `DATASET_PATH`: Location of the dataset ZIP file in Google Drive.
- `OUT_DIR`: Directory where project outputs will be saved.

### Step 5: Run the Notebook

Select:

**Runtime → Run all**

The notebook performs dataset preprocessing, model training, evaluation, result generation, and visualization.

### Step 6: Run the Demo

When the demo cell requests a video, upload a drone or traffic video to test the trained model.

All generated outputs, including graphs, result tables, trained weights, and demo videos, are saved inside `OUT_DIR`.

---

## 13. Using the Fine-Tuned Model

The trained model weights are available at:

`weights/best.pt`

You can use the model to detect objects in an image with the following Python code:

```python
from ultralytics import YOLO

# Load the fine-tuned model
model = YOLO("weights/best.pt")

# Run object detection
results = model.predict(
    "your_image.jpg",
    imgsz=640,
    conf=0.25
)

# Display detection results
results[0].show()
```

### Live Webcam Detection

A webcam detection script is also included:

`demo/demo_webcam.py`

To run it:

1. Install the Ultralytics package.
2. Place `best.pt` next to the webcam script.
3. Execute:

```bash
python demo/demo_webcam.py
```

This allows the fine-tuned model to perform real-time object detection using a webcam.

---

## 14. Repository Structure

```text
Small-Object-Detection-YOLOv8/
│
├── CV_Assignment2_YOLOv8_VisDrone.ipynb
│   └── Complete notebook with code and outputs
│
├── README.md
│   └── Project documentation
│
├── README.txt
│   └── Plain-text documentation
│
├── Report.pdf
│   └── Technical project report
│
├── training_config.yaml
│   └── Complete training configuration
│
├── visdrone.yaml
│   └── Dataset configuration
│
├── results.csv
│   └── Training metrics for every epoch
│
├── weights/
│   └── best.pt
│       └── Fine-tuned YOLOv8s weights
│
├── tables/
│   └── Evaluation result tables (CSV)
│
├── figures/
│   └── Training graphs and visualizations
│
├── detections/
│   └── Sample ground-truth and prediction comparisons
│
└── demo/
    └── demo_webcam.py
        └── Live webcam detection script
```

---

## 15. Conclusion

This project demonstrates that fine-tuning a pretrained YOLOv8s model on drone-specific images can significantly improve small object detection.

The fine-tuned model achieved approximately 3.4 times higher mAP@0.5 and improved small object recall from 3.3% to 31.6%, while maintaining almost the same inference speed.

The results highlight the importance of domain-specific training when applying general-purpose object detection models to challenging aerial environments.

Although some small objects are still difficult to detect, the experiments show that fine-tuning is an effective approach for improving object detection in drone imagery.

---

**Project:** Small Object Detection Using YOLOv8: Baseline vs Fine-Tuned  
**Course:** AI 375 – Computer Vision  
**Assignment:** 2  
**Student:** Manahil Ahmad

