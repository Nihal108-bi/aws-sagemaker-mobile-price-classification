# AWS SageMaker Practice Project - Mobile Price Classification

This is my practice MLOps project to learn the full AWS SageMaker workflow using a scikit-learn model.

## Project Goal
Train and deploy a **RandomForestClassifier** for mobile price range prediction using SageMaker training jobs and endpoints.

## Project Files
- `research.ipynb`: end-to-end experiment notebook (EDA, split, S3 upload, training, deployment, inference, cleanup).
- `script.py`: SageMaker training entry point script.
- `mob_price_classification_train.csv`: source dataset.
- `train-V-1.csv`: training split generated from notebook.
- `test-V-1.csv`: test split generated from notebook.
- `requirements.txt`: minimal Python dependencies.

## Learning Updates
### Updated Progress
- Learned how to work with **S3 using boto3** for storing training data and model artifacts.
- Practiced **IAM role usage** for SageMaker training and deployment access.
- Built an end-to-end SageMaker flow:
  - dataset loading and validation with pandas
  - train/test split (85/15)
  - upload split data to S3
  - run SageMaker SKLearn training job with custom `script.py`
  - save model artifact with `joblib`
  - deploy a real-time endpoint
  - run prediction tests
  - delete endpoint after testing to avoid extra cost
- Improved understanding of how SageMaker passes channels (`train`/`test`) and model paths through environment variables.

## Tech Stack
- Python
- pandas
- numpy
- scikit-learn
- boto3
- AWS SageMaker SDK

## Setup
```bash
pip install -r requirements.txt
```

## How to Run
1. Open `research.ipynb`.
2. Configure your AWS region, S3 bucket, and IAM role in notebook variables.
3. Run notebook cells in order to:
   - prepare data
   - upload data to S3
   - launch training
   - deploy endpoint
   - test inference
4. Run endpoint cleanup cell when done.

## Optional Local Test of Training Script
You can run `script.py` locally with generated CSV files:

```bash
python script.py --train . --test . --model-dir . --train-file train-V-1.csv --test-file test-V-1.csv
```

## Current Focus
I am using this project to strengthen practical understanding of MLOps fundamentals on AWS, especially training/deployment lifecycle and infrastructure-level integration.