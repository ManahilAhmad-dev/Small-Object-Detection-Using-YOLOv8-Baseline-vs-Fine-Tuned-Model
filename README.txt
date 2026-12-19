AI 375 Computer Vision - Assignment 2
Small Object Detection Using YOLOv8: Baseline vs Fine-Tuned Model
Student: Manahil Ahmad

Demo video (Google Drive): ____________________________________________

======================================================================
1. WHAT THIS PROJECT DOES
======================================================================
Compares the pretrained YOLOv8s model (baseline) with the same YOLOv8s
fine-tuned on the VisDrone drone dataset, to see if fine-tuning helps
detect small objects. Both models use the same architecture, the same
image size (640) and exactly the same test images.

Main results (VisDrone test-dev, 1,610 images, 6 common classes):

  Metric              Baseline   Fine-tuned
  Precision           0.289      0.542
  Recall              0.117      0.376
  mAP@0.5             0.113      0.385
  mAP@0.5:0.95        0.062      0.227
  Inference (ms/img)  6.47       6.37
  FPS                 109.1      112.2
  Small-object recall 3.3%       31.6%

======================================================================
2. DATASET
======================================================================
- VisDrone2019-DET (Kaggle: banuprasadb/visdrone-dataset;
  original: https://github.com/VisDrone/VisDrone-Dataset)
- Splits used:
    Train : VisDrone2019-DET-train     6,471 images / 343,204 objects
    Val   : VisDrone2019-DET-val         548 images /  38,759 objects
    Test  : VisDrone2019-DET-test-dev  1,610 images /  75,102 objects
- test-challenge was not used (it has no labels).
- 10 classes: pedestrian, people, bicycle, car, van, truck, tricycle,
  awning-tricycle, bus, motor
- 67.7% of test objects are small (under 32x32 pixels).
- The test set was never used for training or for choosing the model.
  best.pt was chosen using the validation set.
- The dataset is NOT included in this repository (too large).
  Download it from the Kaggle link above.

======================================================================
3. PREPROCESSING
======================================================================
1. VisDrone labels (x, y, w, h, score, category, truncation, occlusion)
   converted to YOLO format (class, cx, cy, w, h; normalised 0-1).
2. Removed "ignored regions" (score 0) and class "others" (category 11).
   Categories 1-10 became classes 0-9.
3. Training augmentations: YOLOv8 defaults (mosaic, HSV colour, flip,
   scale/translate). Mosaic turned off for the last 10 epochs.
4. For the baseline vs fine-tuned comparison, both models are scored on
   the 6 classes shared by COCO and VisDrone:
     person = pedestrian + people, bicycle, car = car + van, truck, bus,
     motorcycle = motor
   (tricycle and awning-tricycle have no COCO class, so they are left out)

======================================================================
4. TRAINING SETTINGS
======================================================================
  Model            : YOLOv8s (starts from COCO-pretrained yolov8s.pt)
  Epochs           : 30
  Batch size       : 16
  Image size       : 640
  Optimizer        : SGD
  Learning rate    : 0.01 (momentum 0.937, weight decay 0.0005)
  Warm-up epochs   : 3
  Random seed      : 42 (deterministic = True)
  Training time    : 1.15 hours on one Tesla T4
  Full config      : training_config.yaml

Evaluation settings (same for both models): test-dev, imgsz 640,
conf 0.001, NMS IoU 0.7, max 300 detections per image.
Speed: batch size 1, conf 0.25, average over 200 test images.

======================================================================
5. EXECUTION ENVIRONMENT
======================================================================
  Platform : Google Colab, Tesla T4 GPU (15 GB)
  Python   : 3.13.18
  PyTorch  : 2.14.1 (CUDA 13.0)
  Libraries: ultralytics 8.4.249, numpy 2.4.6, pandas 2.2.3,
             opencv 4.14.0, matplotlib, pillow

Required libraries:
  pip install ultralytics==8.4.249
  (this also installs torch, torchvision, opencv-python, numpy,
   pandas, matplotlib and pillow)

======================================================================
6. HOW TO REPRODUCE THE RESULTS
======================================================================
1. Download the VisDrone dataset zip from Kaggle and upload it to
   Google Drive.
2. Open CV_Assignment2_YOLOv8_VisDrone.ipynb in Google Colab.
3. Runtime -> Change runtime type -> T4 GPU.
4. In Cell 3, set:
     DATASET_PATH = path of the zip on your Drive
     OUT_DIR      = folder where results will be saved
5. Runtime -> Run all.
6. When the demo cell asks, upload a drone/traffic video.
All tables, figures, best.pt and the demo video are saved to OUT_DIR.

======================================================================
7. FILES IN THIS REPOSITORY
======================================================================
CV_Assignment2_YOLOv8_VisDrone.ipynb  Full notebook with all outputs
README.txt                            This file
Report.pdf                            Technical report
weights/best.pt                       Fine-tuned model weights
training_config.yaml                  Full training configuration
visdrone.yaml                         Dataset configuration
results.csv                           Loss and mAP for every epoch
tables/                               All result tables (CSV)
  comparison.csv                      Baseline vs fine-tuned table
  per_class_comparison.csv            Per-class results
  recall_by_size.csv                  Recall for small/medium/large
  false_positive_analysis.csv         TP / FP / FN counts
  crowded_scenes.csv                  Crowded vs other images
  confidence_scores.csv               Mean confidence of TP and FP
  finetuned_10class_test.csv          Fine-tuned on all 10 classes
  split_sizes.csv, object_sizes.csv, class_counts.csv
figures/                              Graphs
  loss_curves.png                     Training/validation loss curves
  performance_comparison.png          Baseline vs fine-tuned graph
  small_objects_and_fp.png            Recall by size, TP/FP/FN
  confidence_comparison.png           Confidence score comparison
  sample_detections.png               5 test images: GT/base/fine-tuned
detections/                           The 15 sample images separately
demo/demo_webcam.py                   Script for a live webcam demo
Demo video                            On Google Drive (link at the top)
