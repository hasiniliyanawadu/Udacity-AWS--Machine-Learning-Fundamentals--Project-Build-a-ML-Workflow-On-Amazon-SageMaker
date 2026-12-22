# Udacity-AWS--Machine-Learning-Fundamentals--Project-Build-a-ML-Workflow-On-Amazon-SageMaker
End-to-end ML workflow on Amazon SageMaker for Scones Unlimited, using AWS Lambda, Step Functions, notebooks, and execution captures for the Udacity / AWS AI &amp; ML Scholarship.

# Build a ML Workflow For Scones Unlimited On Amazon SageMaker

A project submission for the **Udacity / AWS AI & ML Scholarship Program — AWS Machine Learning Fundamentals Nanodegree**, focused on building, orchestrating, and verifying a machine learning workflow on Amazon SageMaker for Scones Unlimited.

## Project Structure

Based on the contents of `Build-a-ML-Workflow-For-Scones-Unlimited-On-Amazon-SageMaker-main/`:

```text
Build-a-ML-Workflow-For-Scones-Unlimited-On-Amazon-SageMaker-main/
├── .gitattributes
├── README.md
├── lambda.py
├── starter.ipynb
├── starter.html
├── step-function-definition.json
└── images/
    ├── inference_not_met_threshold.png
    ├── log_of_unvalid_function.png
    ├── stepfunction_execution.png
    └── stepfunction_imageclassification.png
```

## Included Files

- **`starter.ipynb` & `starter.html`**: Notebook and exported HTML covering the SageMaker workflow, model setup, and evaluation
- **`lambda.py`**: AWS Lambda function code used within the workflow
- **`step-function-definition.json`**: AWS Step Functions state machine definition orchestrating the pipeline
- **`images/`**: Captures documenting Step Functions execution, image classification flow, inference threshold checks, and invalid-function logs
- **`.gitattributes`**: Repository Git attribute configuration

## Getting Started

1. **Access the project folder in the repository**
   Browse or clone the repository and open `Build-a-ML-Workflow-For-Scones-Unlimited-On-Amazon-SageMaker-main`:
   ```bash
   git clone [https://github.com/hasiniliyanawadu/Udacity-AWS--Machine-Learning-Fundamentals--Project-Build-a-ML-Workflow-On-Amazon-SageMaker.git](https://github.com/hasiniliyanawadu/Udacity-AWS--Machine-Learning-Fundamentals--Project-Build-a-ML-Workflow-On-Amazon-SageMaker.git)
   cd Build-a-ML-Workflow-For-Scones-Unlimited-On-Amazon-SageMaker/Build-a-ML-Workflow-For-Scones-Unlimited-On-Amazon-SageMaker-main
   ```

2. **Inspect the workflow artifacts**
   Review `starter.ipynb` (or `starter.html`), `lambda.py`, `step-function-definition.json`, and the screenshots in `images/`.

## Upload to GitHub

Inside your project folder, initialize Git and push to your repository:

```bash
git init
git add .
git commit -m "Add Build a ML Workflow For Scones Unlimited On Amazon SageMaker project"
git branch -M main
git remote add origin [https://github.com/hasiniliyanawadu/Udacity-AWS--Machine-Learning-Fundamentals--Project-Build-a-ML-Workflow-On-Amazon-SageMaker.git](https://github.com/hasiniliyanawadu/Udacity-AWS--Machine-Learning-Fundamentals--Project-Build-a-ML-Workflow-On-Amazon-SageMaker.git)
git push -u origin main
```

## Acknowledgments

- **AWS AI & ML Scholarship Program** and **Udacity** (*AWS Machine Learning Fundamentals Nanodegree*) for the starter materials, architecture guidelines, and project specifications.
