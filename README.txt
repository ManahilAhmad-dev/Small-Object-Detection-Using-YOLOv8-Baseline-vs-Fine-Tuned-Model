AI 375 Computer Vision - Assignment 2: Small Object Detection Using YOLOv8 (Baseline vs Fine-Tuned)

DATASET
- VisDrone2019-DET (Kaggle: banuprasadb/visdrone-dataset; original: github.com/VisDrone/VisDrone-Dataset)
- Splits used: train = VisDrone2019-DET-train, val = VisDrone2019-DET-val, test = VisDrone2019-DET-test-dev
- Split sizes: train: 6471 images / 343204 objects, val: 548 images / 38759 objects, test: 1610 images / 75102 objects
- 10 classes: pedestrian, people, bicycle, car, van, truck, tricycle, awning-tricycle, bus, motor
- The test set was never used for training or model selection (best.pt chosen on val).

PREPROCESSING
- VisDrone annotations (x,y,w,h,score,category,truncation,occlusion) converted to YOLO format (class cx cy w h, normalised).
- Removed: ignored regions (score 0 / category 0) and category 11 "others". Categories 1-10 -> classes 0-9.
- Training augmentations: Ultralytics defaults (mosaic, HSV, flip, scale/translate), mosaic off for the last 10 epochs.
- Baseline vs fine-tuned comparison uses 6 common classes (person=pedestrian+people, bicycle, car=car+van, truck, bus,
  motorcycle=motor); tricycle and awning-tricycle are excluded because COCO has no such classes.

MODELS AND TRAINING
- Architecture: yolov8s.pt for both models; image size 640 for both training and evaluation.
- Baseline: COCO-pretrained yolov8s.pt, no fine-tuning.
- Fine-tuned: epochs=30, batch=16, imgsz=640, optimizer=SGD, lr0=0.01, momentum=0.937,
  weight_decay=0.0005, warmup_epochs=3, seed=42, deterministic=True. Full config: training_config.yaml
- Evaluation: test-dev, conf=0.001, NMS IoU=0.7, max_det=300; speed at batch 1, conf=0.25.

EXECUTION ENVIRONMENT
- Google Colab, GPU: Tesla T4
- Python 3.13.18, torch 2.14.1+cu130, ultralytics 8.4.249,
  numpy 2.4.6, pandas 2.2.3, opencv 4.14.0
- Random seed: 42

REQUIRED LIBRARIES
- ultralytics==8.4.249 (brings torch, torchvision, opencv-python, numpy, pandas, matplotlib, pillow)

HOW TO REPRODUCE
1. Upload the VisDrone dataset to Google Drive.
2. Open the notebook in Colab, Runtime -> T4 GPU.
3. Set DATASET_PATH and OUT_DIR in cell 3, then Runtime -> Run all.
4. Results: tables/ (CSV), figures/ (PNG), detections/ (sample images), weights/best.pt,
   training_config.yaml, demo/ (demo video + webcam script).

FILES
- weights/best.pt, training_config.yaml, visdrone.yaml
- tables/comparison.csv, per_class_comparison.csv, recall_by_size.csv, false_positive_analysis.csv, crowded_scenes.csv
- figures/loss_curves.png, performance_comparison.png, confidence_comparison.png, sample_detections.png
