# python-ci-cd-demo

# Python CI/CD Demo Project
This is a sample Python project to demonstrate a complete CI/CD pipeline using: 

- Python 3.9
- pytest (for unit testing)
- Docker (for containerization)
- Jenkins (for pipeline automation)
- SonarQube (for code quality analysis)
- AWS ECR (for pushing Docker image)

---

## 📁 Project Structure

python-ci-cd-demo/
├── app/
│ └── main.py
├── tests/
│ └── test_main.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
└── README.md



---

## 🚀 How to Run Locally

### 1. Clone the Repo

```bash
git clone https://github.com/Raajveersutar/python-ci-cd-demo.git
cd python-ci-cd-demo


pip install -r requirements.txt

python app/main.py

pytest


#Build Docker Image:
docker build -t python-ci-cd-demo .

#Run Docker Container:
docker run python-ci-cd-demo

 Jenkins Pipeline Overview
The pipeline includes the following stages:

Clone code from GitHub

Install Python dependencies

Run unit tests using pytest

Perform code quality analysis using SonarQube

Build Docker image of the app

Push Docker image to AWS ECR


| Tool      | Purpose                        |
| --------- | ------------------------------ |
| Python    | Programming language           |
| Pytest    | Testing framework              |
| Docker    | Containerization               |
| Jenkins   | CI/CD automation               |
| SonarQube | Code quality & static analysis |
| AWS ECR   | Docker image registry          |

Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
.\venv\Scripts\Activate.ps1



This project was created for learning and demonstrating a full CI/CD workflow with Python.
Made with ❤️ by Raajveer Sutar


---

