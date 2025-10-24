# Introduction to Data Pipelines

A comprehensive Python-based project demonstrating ETL (Extract, Transform, Load) and ELT (Extract, Load, Transform) pipeline implementation using modern data engineering practices.

## 📋 Project Overview

This project provides hands-on examples of building data pipelines for processing both structured and unstructured data sources. It covers the complete data pipeline lifecycle - from extraction and transformation to loading, testing, and deployment.

## 🏗️ Architecture Patterns

### ETL (Extract, Transform, Load)

- Traditional data pipeline design pattern
- Transform data before loading to destination
- Ideal for structured data processing with pandas

### ELT (Extract, Load, Transform)

- Modern pattern leveraging data warehouses
- Load raw data first, then transform within the database
- Suitable for large-scale tabular data

## 🛠️ Technical Stack

- **Python 3.12+**
- **pandas** - Data manipulation and transformation
- **SQLAlchemy** - Database connectivity and ORM
- **PostgreSQL** - Primary database for data persistence
- **Jupyter Notebooks** - Interactive development and experimentation

## 📁 Project Structure

```
introduction-to-data-pipelines/
├── notebooks/                 # Jupyter notebooks with pipeline examples
├── src/                      # Source code modules
├── tests/                    # Unit tests and validation
├── data/                     # Sample data files
│   ├── raw/                  # Raw data sources
│   └── processed/            # Transformed data outputs
└── pyproject.toml           # Project dependencies and configuration
```

## 🔧 Key Features

### Data Extraction

- CSV, Parquet, and JSON file formats
- SQL databases (PostgreSQL)
- APIs and unstructured data sources
- Nested JSON parsing

### Data Transformation

- pandas DataFrame operations (filtering, grouping, aggregation)
- Data type conversion and validation
- Handling missing values
- Advanced transformations with `.apply()`
- Non-tabular data processing

### Data Loading

- CSV, JSON, Parquet file outputs
- SQL database persistence
- Custom output formatting
- Data validation and integrity checks

### Pipeline Operations

- Logging and monitoring
- Exception handling and error recovery
- Unit testing with pytest
- End-to-end pipeline validation
- Production deployment considerations

## 🚀 Getting Started

### Prerequisites

- Python 3.12 or higher
- PostgreSQL database
- Jupyter Notebook

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd introduction-to-data-pipelines
```

2. Install dependencies:

```bash
pip install poetry
poetry install
```

3. Set up your database connection in the configuration

### Running the Project

Explore the Jupyter notebooks in the `notebooks/` directory:

```bash
jupyter notebook
```

## 📊 Data Sources Supported

- **Structured Data**: CSV, Parquet, SQL databases
- **Semi-structured**: JSON files, APIs
- **Unstructured**: Text, nested JSON objects

## 🧪 Testing & Validation

- Unit testing with pytest fixtures
- DataFrame validation and assertion
- Pipeline checkpoint validation
- End-to-end testing workflows

## 📈 Monitoring & Logging

- Comprehensive logging at DEBUG, INFO, WARNING, and ERROR levels
- Exception handling with try-except blocks
- Performance monitoring and alerting

## 🏭 Production Deployment

- Modular function design for reusability
- Error handling and recovery mechanisms
- Integration with orchestration tools (Airflow, Prefect, Dagster)
- Environment-specific configurations

## 🎯 Learning Objectives

After completing this project, you will be able to:

- Design and implement ETL/ELT pipelines in Python
- Process both structured and unstructured data
- Handle data validation and quality checks
- Implement proper logging and error handling
- Write unit tests for data pipelines
- Deploy and monitor pipelines in production environments

## 📚 Next Steps

Continue your data engineering journey with:

- Introduction to Airflow in Python
- Data Engineer Career Track
- Associate Data Engineer Certification
- Advanced pipeline orchestration

## 👥 Author

**Jiliar Silgado**
[jiliar.silgado@gmail.com](mailto:jiliar.silgado@gmail.com)

---

*This project is part of the ETL AND ELT IN PYTHON course materials, demonstrating real-world data pipeline implementation patterns.*
