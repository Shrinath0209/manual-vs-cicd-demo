# Manual vs CI/CD Comparison

### Objective
To demonstrate the difference between **manual deployment** and **automated CI/CD deployment** using a simple Python application.

---

## Project Overview
This project uses a basic Python calculator app to compare:
- How tasks are performed manually
- How the same tasks are automated using CI/CD

The comparison helps understand why CI/CD is important in modern software development.

---

## Application Details
- Language: Python
- Functionality: Addition of two numbers
- Testing: Pytest
- CI/CD Tool: GitHub Actions

---

## Manual Deployment

### Steps
1. Install dependencies manually
2. Run tests manually
3. Run the application manually

### Commands
```bash
pip install -r requirements.txt
pytest
python calculator.py
