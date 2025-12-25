## CV end-to-end pipeline hackathon

### Training Pipeline Summary

**Core Components:**
- `training_pipeline.ipynb` - Clean modular training system for image classification
- `training_pipeline_colab.ipynb` - Google Colab version
- `model.ipynb` - Ensemble model architectures (Example usage)
- `Augmentation.ipynb` Some custom aguementation

**Features:**
1. **Data Loading**
   - Auto-split with stratification (train/val/test)
   - Pre-split folder support (3 separate folders)
   - Subset sampling for fast experimentation
   - Class distribution tracking

2. **Data Augmentation**
   - Training: Resize, RandomHorizontalFlip, RandomRotation, Normalize
   - Validation: Resize, Normalize only

3. **Model Architectures**
   - SimpleCNN (baseline)
   - EfficientNet-B0/B1 (pretrained)
   - MobileNetV2/V3-Large (pretrained)
   - ResNet18/34 (pretrained)

4. **Ensemble Methods**
   - Soft Voting (average softmax outputs)
   - Weighted Ensemble (learnable weights)
   - Test-Time Augmentation (TTA)
   - Stacking (meta-learner)

5. **Loss Functions**
   - CrossEntropyLoss + Label Smoothing
   - Focal Loss (imbalanced data)
   - Weighted CrossEntropyLoss (class weights)
   - BCEWithLogitsLoss (binary)

6. **Training Features**
   - Early stopping (configurable patience)
   - Learning rate scheduling (CosineAnnealingLR)
   - Best model checkpointing
   - Progress tracking (loss/accuracy per epoch)

7. **Evaluation**
   - Test set evaluation
   - Prediction with probability scores
   - Class label encoding display

**Tech Stack:**
- PyTorch (training framework)
- torchvision (models, transforms, datasets)
- scikit-learn (stratified splitting)
- NumPy (array operations)
