# Deep Learning Data Efficiency Lab
### An Experimental Platform for Achieving High Model Accuracy with Fewer Labeled Training Examples

<p align="center">

  **Optimizing Deep Learning Performance Through Data-Efficient Learning Strategies**

  ![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
  ![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black)
  ![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
  ![PyTorch](https://img.shields.io/badge/PyTorch-Deep_Learning-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
  ![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
  ![Gemini](https://img.shields.io/badge/AI-Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white)

</p>

---

## 1. Project Overview

**Deep Learning Data Efficiency Lab** is an interactive experimental platform designed to investigate how deep learning models can achieve competitive predictive performance using significantly fewer labeled training examples.

Traditional deep learning approaches often depend on large, carefully labeled datasets. However, collecting and annotating massive datasets can be expensive, time-consuming, and difficult to scale.

This project explores alternative learning strategies that improve the utilization of limited labeled data.

The platform provides an integrated environment where users can:

- Upload and manage datasets.
- Configure different data-efficiency strategies.
- Create and execute machine learning experiments.
- Compare model performance across different training-data budgets.
- Visualize accuracy, loss, precision, recall, and F1-score.
- Analyze the impact of data augmentation and transfer learning.
- Explore few-shot, semi-supervised, and active learning approaches.
- Generate AI-powered experiment explanations using Google Gemini.
- Create downloadable experiment reports.

The primary objective is to demonstrate that intelligent learning strategies can reduce labeled-data requirements while maintaining useful model performance.

### Core Research Question

**Can a deep learning model achieve high predictive accuracy using only a small fraction of the labeled training data?**

The platform investigates this question through controlled experiments and comparative evaluation.

---

## 2. Problem Statement

Deep learning models generally require substantial amounts of labeled data to learn meaningful representations and generalize effectively.

However, real-world machine learning applications frequently encounter the following challenges:

1. **High Annotation Costs:** Manually labeling large datasets requires significant human effort.
2. **Limited Training Data:** Many domains have insufficient labeled examples.
3. **Data Imbalance:** Some categories contain substantially fewer examples than others.
4. **Training Complexity:** Larger datasets increase computational and training requirements.
5. **Poor Generalization:** Models trained on limited examples may overfit.
6. **Inefficient Data Utilization:** Traditional training pipelines may not extract maximum value from available examples.

This project addresses these challenges by implementing and comparing data-efficient learning strategies within a unified experimental environment.

---

## 3. Project Objectives

The major objectives are:

- Develop an interactive platform for data-efficiency experimentation.
- Investigate model performance under different labeled-data budgets.
- Implement multiple data-efficient learning strategies.
- Compare baseline training against optimized training approaches.
- Reduce dependence on large labeled datasets.
- Visualize training and evaluation metrics.
- Provide experiment-level tracking and historical comparisons.
- Integrate Google Gemini for intelligent experiment interpretation.
- Generate structured reports containing experimental findings.
- Maintain a lightweight architecture suitable for CPU-based development.

---

## 4. Key Features

### 4.1 Dataset Management

The platform supports dataset registration, uploading, preprocessing, and management.

Features include:

- Dataset upload functionality.
- Image dataset support.
- Dataset metadata management.
- Dataset preview.
- Class distribution analysis.
- Training, validation, and testing splits.
- Dataset size configuration.
- Dataset preprocessing.
- Dataset registry.

Supported demonstration datasets:

- MNIST
- CIFAR-10
- Custom image datasets

### 4.2 Data-Efficient Learning Strategies

The platform explores multiple approaches to learning effectively from limited labeled examples.

| Strategy | Description |
|---|---|
| Baseline Learning | Standard supervised training using available labeled data. |
| Data Augmentation | Generates additional training variations from existing samples. |
| Transfer Learning | Reuses representations learned by pretrained models. |
| Few-Shot Learning | Learns new categories using a small number of labeled examples. |
| Semi-Supervised Learning | Combines labeled and unlabeled examples. |
| Active Learning | Selects informative samples for labeling. |
| Self-Supervised Learning | Learns useful representations through automatically generated learning objectives. |

### 4.3 Experiment Management

Users can create, configure, execute, and monitor experiments.

Experiment configuration includes:

- Experiment name.
- Dataset selection.
- Learning strategy.
- Model selection.
- Labeled-data percentage.
- Training epochs.
- Batch size.
- Learning rate.
- Random seed.
- Evaluation configuration.

Experiment tracking includes:

- Experiment status.
- Training progress.
- Execution logs.
- Model configuration.
- Evaluation metrics.
- Execution duration.
- Experiment history.

### 4.4 Performance Evaluation

Each experiment can be evaluated using multiple machine learning metrics.

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall prediction correctness. |
| Precision | Measures the correctness of positive predictions. |
| Recall | Measures the proportion of actual positive examples identified. |
| F1-Score | Combines precision and recall. |
| Loss | Measures model prediction error. |
| Confusion Matrix | Analyzes class-level prediction performance. |

### 4.5 Data Efficiency Analysis

One of the most important features is the ability to compare model performance under different labeled-data budgets.

For example:

- 10% labeled training data.
- 20% labeled training data.
- 50% labeled training data.
- 75% labeled training data.
- 100% labeled training data.

The platform visualizes how different learning strategies perform as the amount of labeled data changes.

### 4.6 AI-Powered Insights

Google Gemini integration provides intelligent explanations of experimental results.

The AI module can:

- Explain model performance.
- Interpret evaluation metrics.
- Compare learning strategies.
- Identify possible overfitting.
- Suggest improvements.
- Explain the impact of limited labeled data.
- Generate experiment summaries.
- Recommend suitable learning strategies.

Gemini is used for analysis and explanations, not as a replacement for actual model training or evaluation.

### 4.7 Report Generation

The reporting module supports structured experiment documentation.

Reports can contain:

- Experiment information.
- Dataset details.
- Learning strategy.
- Model configuration.
- Training parameters.
- Evaluation metrics.
- Performance visualizations.
- AI-generated interpretation.
- Recommendations.
- Experimental conclusions.

Supported export formats:

- PDF
- JSON

---

## 5. System Architecture

The project follows a modular full-stack architecture.

```text
                  USER
                   |
                   v
        +----------------------+
        |    React Frontend    |
        |                      |
        | Dashboard            |
        | Dataset Management   |
        | Experiment Wizard    |
        | Results Visualization|
        | AI Insights           |
        | Reports               |
        +----------------------+
                   |
                   | REST API
                   v
        +----------------------+
        |    FastAPI Backend   |
        |                      |
        | API Routes           |
        | Authentication       |
        | Business Services    |
        | Experiment Manager   |
        | Report Manager       |
        +----------------------+
                   |
          +--------+---------+
          |                  |
          v                  v
+------------------+  +-------------------+
| Machine Learning |  | Gemini AI Service |
| Pipeline         |  |                   |
|                  |  | Result Analysis   |
| Data Processing  |  | Recommendations   |
| Augmentation     |  | Experiment Reports|
| Transfer Learning|  +-------------------+
| Few-Shot Learning|
| Active Learning  |
| Evaluation       |
+------------------+
          |
          v
+----------------------+
| Database Layer       |
|                      |
| Users                |
| Datasets             |
| Experiments          |
| Strategies           |
| Results              |
| AI Insights          |
| Reports              |
| Experiment Logs      |
+----------------------+
```

### Architecture Components

**Frontend Layer**

Provides the interactive user interface and visualization dashboard.

**Backend Layer**

Handles API requests, validation, experiment management, and communication between application modules.

**Machine Learning Layer**

Implements data processing, training strategies, model evaluation, and experiment execution.

**AI Integration Layer**

Uses Google Gemini to interpret experimental results and provide recommendations.

**Database Layer**

Stores datasets, experiment configurations, execution information, evaluation results, and reports.

---

## 6. Technology Stack

### Frontend

- React.js
- Vite
- JavaScript
- Tailwind CSS
- Axios
- React Router
- Recharts
- Framer Motion
- Lucide React
- Zustand
- React Hot Toast

### Backend

- Python
- FastAPI
- Uvicorn
- SQLAlchemy
- Pydantic
- Python Multipart
- Python Dotenv

### Machine Learning

- PyTorch
- Torchvision
- Scikit-learn
- NumPy
- Pandas
- Pillow
- Matplotlib
- Seaborn

### AI Integration

- Google Gemini API
- Structured AI responses
- AI-assisted experiment interpretation

### Database

- PostgreSQL
- SQLite for lightweight local development
- SQLAlchemy ORM

### Development and Deployment

- Git
- GitHub
- Docker
- Docker Compose
- Redis and Celery for optional background execution

---

## 7. Learning Strategies Explained

### 7.1 Baseline Supervised Learning

Baseline learning establishes a reference point for comparing other strategies.

The model is trained using the original labeled dataset without additional data-efficiency techniques.

Purpose:

- Establish reference accuracy.
- Measure performance with limited data.
- Identify overfitting.
- Compare optimized approaches against conventional training.

### 7.2 Data Augmentation

Data augmentation increases training diversity by applying transformations to existing samples.

Examples:

- Random rotation.
- Horizontal flipping.
- Random cropping.
- Resizing.
- Color jitter.
- Random affine transformations.

Benefits:

- Improves training-data diversity.
- Reduces overfitting.
- Encourages better generalization.
- Makes better use of existing labeled examples.

### 7.3 Transfer Learning

Transfer learning reuses knowledge from a model previously trained on a large dataset.

Instead of training an entire neural network from scratch, pretrained representations are reused.

Supported demonstration architectures may include:

- MobileNetV2.
- ResNet18.

The feature extraction layers can be frozen while a smaller classification head is trained on the target dataset.

Benefits:

- Reduces training time.
- Reduces the amount of task-specific labeled data needed.
- Provides useful pretrained visual representations.

### 7.4 Few-Shot Learning

Few-shot learning investigates how models can recognize new categories using only a limited number of labeled examples.

The platform can demonstrate a prototype-based approach.

Basic workflow:

1. Select a small support set.
2. Extract feature representations.
3. Calculate class prototypes.
4. Compare query examples against prototypes.
5. Predict the nearest class.

Distance-based classification can use Euclidean distance or cosine similarity.

### 7.5 Semi-Supervised Learning

Semi-supervised learning combines labeled and unlabeled data.

A demonstration implementation can use pseudo-labeling.

Workflow:

1. Train an initial model using labeled examples.
2. Predict labels for unlabeled examples.
3. Select predictions above a confidence threshold.
4. Add selected examples to the training set with pseudo-labels.
5. Retrain or fine-tune the model.
6. Evaluate on a separate labeled test set.

### 7.6 Active Learning

Active learning aims to identify which unlabeled examples would be most useful to label.

The platform can simulate uncertainty-based sample selection.

Workflow:

1. Train a model using an initial labeled subset.
2. Predict probabilities for unlabeled examples.
3. Calculate prediction uncertainty.
4. Select the most uncertain examples.
5. Simulate adding their labels.
6. Retrain and evaluate.

This approach helps investigate whether intelligently selecting training samples can improve data efficiency.

### 7.7 Self-Supervised Learning

Self-supervised learning uses automatically constructed learning objectives to learn useful data representations without requiring manually labeled examples for every training sample.

A lightweight demonstration can explore contrastive representation learning or pretrained feature extraction.

This module is optional because full self-supervised training can be computationally expensive.

---

## 8. Project Directory Structure

```text
deep-learning-data-efficiency-lab/
│
├── README.md
├── .gitignore
├── docker-compose.yml
├── requirements.txt
├── package.json
│
├── docs/
│   ├── PROJECT_OVERVIEW.md
│   ├── STRATEGIES_EXPLAINED.md
│   ├── API_DOCUMENTATION.md
│   ├── DB_SCHEMA.md
│   └── DEMO_SCRIPT.md
│
├── datasets/
│   ├── raw/
│   │   ├── mnist_subset/
│   │   ├── cifar10_subset/
│   │   └── custom_uploaded/
│   ├── processed/
│   │   ├── augmented/
│   │   ├── splits/
│   │   └── embeddings/
│   └── dataset_registry.json
│
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── __init__.py
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes_datasets.py
│   │   ├── routes_experiments.py
│   │   ├── routes_strategies.py
│   │   ├── routes_results.py
│   │   ├── routes_ai_insights.py
│   │   ├── routes_reports.py
│   │   └── routes_health.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── database.py
│   │   ├── security.py
│   │   ├── logger.py
│   │   ├── exceptions.py
│   │   └── gemini_client.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── dataset_model.py
│   │   ├── experiment_model.py
│   │   ├── strategy_model.py
│   │   ├── result_model.py
│   │   ├── report_model.py
│   │   └── user_model.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── dataset_schema.py
│   │   ├── experiment_schema.py
│   │   ├── strategy_schema.py
│   │   ├── result_schema.py
│   │   ├── report_schema.py
│   │   └── ai_insight_schema.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── dataset_service.py
│   │   ├── experiment_service.py
│   │   ├── strategy_service.py
│   │   ├── result_service.py
│   │   ├── report_service.py
│   │   ├── ai_insight_service.py
│   │   └── metrics_service.py
│   │
│   ├── ml/
│   │   ├── __init__.py
│   │   ├── data_loader.py
│   │   ├── preprocessing.py
│   │   ├── augmentation.py
│   │   ├── transfer_learning.py
│   │   ├── few_shot.py
│   │   ├── semi_supervised.py
│   │   ├── active_learning.py
│   │   ├── self_supervised.py
│   │   ├── model_factory.py
│   │   ├── trainer.py
│   │   ├── evaluator.py
│   │   ├── embedding_extractor.py
│   │   └── experiment_runner.py
│   │
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── file_handler.py
│   │   ├── image_utils.py
│   │   ├── metrics_calculator.py
│   │   ├── chart_generator.py
│   │   ├── validators.py
│   │   └── constants.py
│   │
│   ├── tasks/
│   │   ├── __init__.py
│   │   ├── celery_worker.py
│   │   ├── train_task.py
│   │   ├── evaluate_task.py
│   │   └── report_task.py
│   │
│   ├── uploads/
│   │   └── .gitkeep
│   │
│   ├── outputs/
│   │   ├── models/
│   │   ├── charts/
│   │   ├── reports/
│   │   └── logs/
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_datasets.py
│       ├── test_experiments.py
│       ├── test_strategies.py
│       ├── test_ml_pipeline.py
│       └── test_api.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   ├── .env.example
│   ├── public/
│   │   ├── logo.svg
│   │   └── illustrations/
│   │       ├── hero-brain.svg
│   │       ├── empty-state.svg
│   │       └── loading-spinner.svg
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── assets/
│       │   ├── fonts/
│       │   ├── icons/
│       │   └── images/
│       │
│       ├── api/
│       │   ├── axiosClient.js
│       │   ├── datasetsApi.js
│       │   ├── experimentsApi.js
│       │   ├── strategiesApi.js
│       │   ├── resultsApi.js
│       │   ├── aiInsightsApi.js
│       │   └── reportsApi.js
│       │
│       ├── components/
│       │   ├── layout/
│       │   ├── ui/
│       │   ├── charts/
│       │   ├── dashboard/
│       │   ├── datasets/
│       │   ├── experiments/
│       │   ├── strategies/
│       │   ├── results/
│       │   ├── ai/
│       │   └── common/
│       │
│       ├── pages/
│       │   ├── Dashboard.jsx
│       │   ├── Datasets.jsx
│       │   ├── DatasetDetail.jsx
│       │   ├── Experiments.jsx
│       │   ├── NewExperiment.jsx
│       │   ├── ExperimentDetail.jsx
│       │   ├── Strategies.jsx
│       │   ├── Results.jsx
│       │   ├── CompareResults.jsx
│       │   ├── AIInsights.jsx
│       │   ├── Reports.jsx
│       │   ├── ReportDetail.jsx
│       │   ├── Settings.jsx
│       │   └── NotFound.jsx
│       │
│       ├── hooks/
│       ├── context/
│       ├── store/
│       ├── routes/
│       ├── utils/
│       └── styles/
│
├── database/
│   ├── schema.sql
│   ├── seed_data.sql
│   ├── migrations/
│   │   ├── 001_initial.sql
│   │   ├── 002_add_reports.sql
│   │   └── 003_add_ai_insights.sql
│   ├── er_diagram.md
│   └── backup/
│       └── .gitkeep
│
└── scripts/
    ├── setup_db.py
    ├── download_datasets.py
    ├── run_backend.sh
    ├── run_frontend.sh
    ├── run_all.sh
    └── seed_demo_data.py
```

---

## 9. Database Design

The database maintains experiment information, dataset metadata, model configurations, and evaluation results.

### Main Database Tables

| Table | Responsibility |
|---|---|
| users | Stores user information. |
| datasets | Stores dataset metadata and file locations. |
| experiments | Stores experiment configurations and statuses. |
| strategies | Stores available learning strategies. |
| results | Stores evaluation metrics. |
| ai_insights | Stores Gemini-generated analysis. |
| reports | Stores generated experiment reports. |
| experiment_logs | Stores experiment execution logs. |

### Database Relationships

- A user can register multiple datasets.
- A user can create multiple experiments.
- A dataset can be associated with multiple experiments.
- An experiment can contain one or more result records.
- An experiment can generate multiple AI insights.
- An experiment can generate multiple reports.
- An experiment can have multiple execution logs.
- Strategies can be associated with multiple experiments.

### Example Result Record

```json
{
  "experiment_name": "Transfer Learning - 20% Data",
  "strategy": "transfer_learning",
  "dataset": "MNIST",
  "labeled_samples": 12000,
  "accuracy": 0.94,
  "precision": 0.93,
  "recall": 0.94,
  "f1_score": 0.935,
  "training_epochs": 5,
  "execution_status": "completed"
}
```

*The values above illustrate the expected result format, not measured experimental findings.*

---

## 10. Machine Learning Pipeline

The machine learning pipeline is responsible for executing experiments consistently.

### Pipeline Workflow

```text
Dataset Selection
       |
       v
Dataset Validation
       |
       v
Preprocessing
       |
       v
Labeled Data Selection
       |
       v
Learning Strategy Selection
       |
       v
Model Initialization
       |
       v
Model Training
       |
       v
Model Evaluation
       |
       v
Metric Calculation
       |
       v
Result Persistence
       |
       v
Visualization and AI Analysis
       |
       v
Report Generation
```

### Experiment Execution

The experiment runner coordinates:

1. Dataset loading.
2. Data preprocessing.
3. Training-data selection.
4. Strategy initialization.
5. Model creation.
6. Training execution.
7. Evaluation.
8. Metric calculation.
9. Database persistence.
10. Result generation.

All strategies should use consistent data splits and evaluation conditions when comparisons are intended to be fair.

The test set must remain separate from training, pseudo-labeling, and active-learning selection.

---

## 11. Data Efficiency Experimentation

The central experimental objective is to understand how model performance changes when the amount of labeled training data is reduced.

### Example Experiment Matrix

| Experiment | Labeled Data | Strategy |
|---|---:|---|
| Experiment 1 | 10% | Baseline |
| Experiment 2 | 20% | Baseline |
| Experiment 3 | 50% | Baseline |
| Experiment 4 | 20% | Data Augmentation |
| Experiment 5 | 20% | Transfer Learning |
| Experiment 6 | 10% | Few-Shot Learning |
| Experiment 7 | 20% | Semi-Supervised Learning |
| Experiment 8 | 20% | Active Learning |

### Main Evaluation Questions

- Which strategy performs best with limited labeled data?
- How does accuracy change when training data decreases?
- Does transfer learning improve performance?
- Does augmentation reduce overfitting?
- Can active learning reduce labeling requirements?
- How does semi-supervised learning use unlabeled examples?
- Which method provides the best performance-to-data trade-off?

### Data Efficiency Visualization

The most important visualization is the Data Efficiency Comparison Chart.

It plots:

- X-axis: Percentage of labeled training data.
- Y-axis: Model accuracy.
- Separate curves: Different learning strategies.

This visualization provides a direct comparison of how effectively each strategy utilizes labeled training examples.

---

## 12. API Documentation

The backend exposes REST APIs through FastAPI.

Base URL:

```text
http://localhost:8000
```

Interactive Swagger documentation:

```text
http://localhost:8000/docs
```

### Health APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/health | Application health check. |

### Dataset APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/datasets | Retrieve datasets. |
| POST | /api/datasets | Upload/register dataset. |
| GET | /api/datasets/{id} | Retrieve dataset details. |
| DELETE | /api/datasets/{id} | Delete a dataset. |

### Experiment APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/experiments | Retrieve experiments. |
| POST | /api/experiments | Create an experiment. |
| GET | /api/experiments/{id} | Retrieve experiment details. |
| POST | /api/experiments/{id}/run | Execute an experiment. |
| DELETE | /api/experiments/{id} | Delete an experiment. |

### Strategy APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/strategies | Retrieve available strategies. |
| GET | /api/strategies/{id} | Retrieve strategy information. |

### Results APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/results | Retrieve experiment results. |
| GET | /api/results/{id} | Retrieve result details. |
| GET | /api/results/compare | Compare experiment results. |

### AI Insights APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/ai-insights/generate | Generate AI insights. |
| GET | /api/ai-insights/{id} | Retrieve AI insights. |

### Report APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/reports | Retrieve reports. |
| POST | /api/reports/generate | Generate a report. |
| GET | /api/reports/{id} | Retrieve report details. |
| GET | /api/reports/{id}/download | Download a report. |

*These endpoints describe the planned API contract. Actual availability depends on the implemented backend routes.*

---

## 13. Frontend Application

The frontend provides an interactive research dashboard.

### Dashboard

Displays:

- Total datasets.
- Total experiments.
- Average model accuracy.
- Best-performing strategy.
- Recent experiments.
- Training performance charts.
- Strategy leaderboard.
- Data efficiency analysis.

### Dataset Management

Allows users to:

- Upload datasets.
- View dataset information.
- Preview image samples.
- Analyze class distribution.
- Configure data splits.
- Manage registered datasets.

### Experiment Configuration

Provides a step-by-step experiment wizard.

**Step 1:** Select dataset.

**Step 2:** Select learning strategy.

**Step 3:** Configure model parameters.

**Step 4:** Configure labeled-data percentage.

**Step 5:** Start experiment.

### Experiment Details

Displays:

- Experiment configuration.
- Execution status.
- Training progress.
- Training logs.
- Accuracy and loss curves.
- Evaluation metrics.

### Results Comparison

Allows users to compare multiple experiments through:

- Performance tables.
- Accuracy charts.
- Loss curves.
- Confusion matrices.
- Data-efficiency graphs.

### AI Insights

Provides Gemini-powered analysis and recommendations.

### Reports

Allows users to view and export experimental reports.

---

## 14. Google Gemini Integration

Google Gemini is integrated as an intelligent analysis assistant.

### Integration Workflow

```text
Experiment Completed
        |
        v
Collect Experiment Metrics
        |
        v
Prepare Structured Context
        |
        v
Send Context to Gemini API
        |
        v
Generate AI Interpretation
        |
        v
Validate Structured Response
        |
        v
Store AI Insights
        |
        v
Display in React Dashboard
```

### Example AI Analysis Request

```json
{
  "dataset": "MNIST",
  "strategy": "data_augmentation",
  "labeled_data_percentage": 20,
  "accuracy": 0.92,
  "precision": 0.91,
  "recall": 0.92,
  "f1_score": 0.915,
  "epochs": 5
}
```

### Expected AI Response Format

```json
{
  "summary": "The experiment achieved the supplied accuracy using a limited labeled training subset.",
  "observations": [
    "The reported metrics indicate useful classification performance.",
    "Augmentation may improve robustness by increasing training variation."
  ],
  "recommendations": [
    "Compare against a baseline using the same data split.",
    "Evaluate multiple random seeds.",
    "Inspect class-wise precision and recall."
  ],
  "conclusion": "Additional controlled experiments are required to establish the benefit of augmentation."
}
```

AI-generated conclusions should be treated as recommendations rather than independently verified scientific findings.

---

## 15. CPU-Friendly Development Strategy

The project is designed to run on systems without dedicated GPU hardware.

### Optimization Techniques

- Small dataset subsets.
- Lightweight neural network architectures.
- CPU-compatible PyTorch.
- Limited training epochs.
- Reduced batch sizes.
- Frozen pretrained feature extractors.
- Efficient preprocessing.
- Cached dataset loading.
- Optional asynchronous background execution.
- Gemini API for natural-language analysis instead of local LLM inference.

### Recommended Configuration

| Parameter | Suggested Value |
|---|---|
| Device | CPU |
| Dataset | MNIST subset |
| Training Samples | 100–1,000 initially |
| Epochs | 5–10 |
| Batch Size | 16–32 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Image Size | 28×28 or 64×64 |
| Model | Small CNN |
| AI Provider | Google Gemini |

For transfer-learning demonstrations, use a lightweight pretrained architecture with appropriate image preprocessing.

Note that pretrained weights may require an initial download. Training time varies based on the hardware, dataset, and model configuration.

---

## 16. Installation and Setup

### Prerequisites

Install the following:

- Python 3.10 or higher.
- Node.js 18 or higher.
- npm.
- Git.
- PostgreSQL (if using PostgreSQL).
- Google Gemini API key.

### Step 1: Clone Repository

```bash
git clone https://github.com/vishakha2121/data-efficiency-lab.git

cd data-efficiency-lab
```

### Step 2: Create Python Virtual Environment

Windows:

```bash
python -m venv venv
```

Activate:

```bash
venv\Scripts\activate
```

### Step 3: Install Backend Dependencies

```bash
pip install --upgrade pip

pip install -r requirements.txt
```

For CPU-only PyTorch installation, install the compatible CPU builds of `torch` and `torchvision` using the official PyTorch installation instructions.

### Step 4: Configure Environment Variables

Create a `.env` file in the project root or configure the backend environment according to `config.py`.

Example:

```env
APP_NAME=Deep Learning Data Efficiency Lab
APP_ENV=development
DEBUG=True

DATABASE_URL=sqlite:///./data_efficiency.db

GEMINI_API_KEY=your_gemini_api_key

SECRET_KEY=replace_with_a_secure_random_secret

BACKEND_HOST=127.0.0.1
BACKEND_PORT=8000

UPLOAD_DIR=backend/uploads
OUTPUT_DIR=backend/outputs

MAX_UPLOAD_SIZE=10485760
```

Never commit actual API keys, passwords, or secrets to GitHub.

### Step 5: Start Backend

From the project root:

```bash
uvicorn backend.app:app --reload --host 127.0.0.1 --port 8000
```

Backend:

```text
http://localhost:8000
```

Swagger documentation:

```text
http://localhost:8000/docs
```

### Step 6: Install Frontend Dependencies

Open another terminal:

```bash
cd frontend

npm install
```

### Step 7: Configure Frontend Environment

Create `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Do not put the Gemini API key in the frontend. Keep it on the backend.

### Step 8: Start Frontend

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

### Step 9: Run the Application

Open the frontend URL in your browser.

The application should connect to the FastAPI backend and provide access to the dashboard, datasets, experiments, results, and AI insights.

---

## 17. Testing

Testing is an important part of validating the complete experimental pipeline.

Run backend tests:

```bash
pytest backend/tests -v
```

Run frontend:

```bash
cd frontend
npm run dev
```

Build frontend:

```bash
npm run build
```

### Recommended Test Scenarios

1. Verify backend health.
2. Register a dataset.
3. Upload a supported dataset.
4. Validate preprocessing.
5. Create a baseline experiment.
6. Execute a training pipeline.
7. Evaluate the trained model.
8. Verify stored evaluation metrics.
9. Compare multiple experiments.
10. Generate AI insights.
11. Generate a report.
12. Verify report downloads.

---

## 18. Experimental Evaluation and Scientific Reproducibility

To ensure meaningful comparisons, experiments should follow consistent evaluation protocols.

### Important Experimental Controls

- Use identical train, validation, and test partitions.
- Keep the test dataset independent.
- Use consistent evaluation metrics.
- Record model configurations.
- Record random seeds.
- Track training-data sizes.
- Record execution duration.
- Avoid data leakage.
- Report results across multiple seeds when practical.

### Important Considerations

Data augmentation creates additional transformed views of existing samples. It does not create independently labeled ground-truth observations.

Transfer learning reuses previously learned representations and should be clearly distinguished from training entirely from scratch.

Few-shot, semi-supervised, and active-learning approaches use different assumptions and should not be compared without explaining their evaluation protocols.

For example, active learning may use a sequence of labeling rounds, whereas baseline supervised learning may use a fixed labeled subset.

Therefore, the platform should report the actual number of unique labeled examples and the labeling budget used by each experiment.

---

## 19. Expected Outcomes

The platform is intended to help investigate the following:

- Whether transfer learning improves performance with limited labels.
- Whether augmentation reduces overfitting.
- Whether semi-supervised learning benefits from unlabeled examples.
- Whether active learning identifies more informative samples.
- How few-shot learning performs with limited support examples.
- How model accuracy changes with increasing labeled-data budgets.
- Which strategy offers the best balance between predictive performance and annotation cost.

Actual outcomes must be determined by executing experiments and recording their results.

---

## 20. Future Enhancements

Potential extensions include:

### Advanced Machine Learning

- Meta-learning algorithms.
- Prototypical Networks.
- Siamese Networks.
- Model-agnostic meta-learning (MAML).
- Advanced contrastive learning.
- Knowledge distillation.
- Bayesian active learning.
- Uncertainty estimation.
- Automated hyperparameter optimization.

### Advanced Analytics

- Statistical significance testing.
- Confidence intervals.
- Multi-seed experiment comparison.
- Label-efficiency curves.
- Learning-curve analysis.
- Computational-cost comparison.
- Carbon and energy consumption estimation.

### Platform Improvements

- User authentication and authorization.
- Experiment scheduling.
- Distributed training support.
- Cloud dataset storage.
- Model registry.
- Experiment versioning.
- Real-time execution monitoring.
- Advanced report templates.
- Collaborative experiment management.

### AI Enhancements

- Natural-language experiment queries.
- Automated strategy recommendations.
- AI-assisted experiment planning.
- Comparative research summaries.
- Intelligent anomaly explanations.

---

## 21. Project Limitations

This project is intended as a lightweight research and educational demonstration.

Current design considerations:

- CPU-based experiments are intentionally small.
- Large-scale neural network training is outside the primary scope.
- Pretrained model performance depends on the selected architecture and dataset.
- Few-shot and self-supervised learning demonstrations may use simplified implementations.
- Gemini-generated interpretations depend on the quality of supplied experimental data.
- Results are not guaranteed to generalize to all datasets.
- The platform is not intended to replace large-scale production ML infrastructure.

---

## 22. Demo Workflow

A typical demonstration can follow this sequence:

1. Open the application dashboard.
2. Show the available datasets.
3. Register or select MNIST.
4. Create a baseline experiment.
5. Configure a small labeled-data budget.
6. Execute the experiment.
7. Review training progress.
8. Open the experiment results.
9. Create another experiment using transfer learning or augmentation.
10. Compare the results.
11. Open the Data Efficiency Comparison Chart.
12. Generate Gemini-powered insights.
13. Export the experiment report.

### Recommended Demo Highlight

The strongest demonstration is a controlled comparison between baseline training and a data-efficient learning strategy using the same dataset split and evaluation protocol.

Show the amount of labeled data used alongside the resulting accuracy.

This demonstrates the project's central research objective rather than simply showcasing a collection of dashboard components.

---

## 23. Repository Information

**Project Name:** Deep Learning Data Efficiency Lab

**Repository:** [data-efficiency-lab](https://github.com/vishakha2121/data-efficiency-lab)

**Project Category:** Artificial Intelligence / Machine Learning / Deep Learning

**Architecture:** Full-Stack Web Application

**Frontend:** React.js

**Backend:** Python FastAPI

**Database:** PostgreSQL / SQLite

**Machine Learning:** PyTorch / Scikit-learn

**AI Integration:** Google Gemini API

**Execution Environment:** CPU-Friendly Local Development

---

## 24. Learning Outcomes

Developing this project provides practical experience in:

- Deep learning experimentation.
- Data-efficient machine learning.
- Supervised and semi-supervised learning.
- Transfer learning.
- Few-shot learning.
- Active learning.
- Data augmentation.
- Model evaluation.
- Experiment tracking.
- Full-stack application development.
- REST API design.
- SQL database integration.
- AI API integration.
- Data visualization.
- Scientific reproducibility.
- End-to-end ML pipeline development.

---

## 25. Conclusion

Deep Learning Data Efficiency Lab explores an important challenge in modern artificial intelligence: achieving useful model performance without depending entirely on massive labeled datasets.

By combining multiple learning strategies, controlled experiments, interactive visualizations, and AI-powered interpretation, the platform creates a unified environment for investigating data-efficient deep learning.

Its modular architecture connects frontend visualization, backend orchestration, machine learning experimentation, database persistence, and intelligent reporting.

The central goal is not simply to train a model with high accuracy, but to understand **how much labeled data is required, which learning strategy works best, and how effectively available training examples can be utilized.**

**Less labeled data. Smarter learning. Better data efficiency.**

---

<p align="center">

  **Deep Learning Data Efficiency Lab**

  *Exploring the Future of Data-Efficient Artificial Intelligence.*

</p>