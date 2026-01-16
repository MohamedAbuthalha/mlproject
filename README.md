# Doctor Recommendations System
## Steps for Running the Project
- Clone the project repository first
- Go to the project directory and do the following.
- Make the docker image of the project using the following command:

    ```
    sudo docker build -t backend:latest -f Dockerfile .
    ```
- Run the following command to run the project

    ```
    sudo docker run -p 8000:8000  backend:latest  
    ```

- Send POST Request to this endpoint
    ```
    http://0.0.0.0:8000/api/recommend-doc
    ```
- Sample Input
    ```
    {
        "symptoms" : "leg pain with difficulty to walk"
    }
    ```
- Sample Output
    ```
   {
    "data": 
        [
            {
            "Osteoarthristis": "Rheumatologist"
            },
            {
            "Arthritis": "Rheumatologist"
            }
        ]
    }
    ```


# To run it without docker container on local machine
* Notice Your python version should be 3.8.x
1. python3.8 -m venv venv
2. Activate your virtual environment
3. pip install -r requirements.txt
4. python -m spacy download en_core_web_md
5. python -m pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.1/en_core_sci_md-0.5.1.tar.gz
6. cd HospitalManagement
7. python manage.py runserver

- Send POST Request to this endpoint
    ```
    http://0.0.0.0:8000/api/recommend-doc
    ```
- Sample Input
    ```
    {
        "symptoms" : "leg pain with difficulty to walk"
    }
    ```
- Sample Output
    ```
   {
    "data": 
        [
            {
            "Osteoarthristis": "Rheumatologist"
            },
            {
            "Arthritis": "Rheumatologist"
            }
        ]
    }
    ```
Perfect! Here's a clean, **complete README.md draft** for your project, including all the steps we did, the working commands, and a **versions table** at the end:

````markdown
# Doctor Recommendation System

A Django-based hospital management and doctor recommendation system with AI-powered disease prediction using SciSpacy.

---

## Project Setup

These instructions will help you set up and run the project on your local machine.

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd Doctor-recommendation-system/HospitalManagement
````

---

### 2. Create and Activate a Virtual Environment

```bash
python -m venv venv
# Activate the virtual environment
venv\Scripts\activate    # Windows
# source venv/bin/activate # Linux / Mac
```

---

### 3. Install Python Dependencies

```bash
pip install -r ../requirements.txt
```

**Note:** We resolved dependency conflicts for SciSpacy and Spacy manually. The following versions are confirmed to work:

```bash
pip install spacy==3.4.4 scispacy==0.6.2 en-core-sci-md==0.5.1
```

---

### 4. Download the SciSpacy Model

```bash
python -m spacy download en_core_sci_md
```

---

### 5. Apply Migrations

```bash
python manage.py migrate
```

---

### 6. Run the Development Server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` in your browser.

> The root `/` may show 404 if no default homepage is configured. Use API endpoints to test functionality.

---

### 7. Testing API Endpoints

You can use **Thunder Client** (VS Code extension) or **curl** commands in terminal to test endpoints.

Example:

```bash
curl -X POST http://127.0.0.1:8000/api/predict/ -H "Content-Type: application/json" -d '{"symptoms": "headache, fever"}'
```

---

## Notes

* This project uses Django 4.1.7 and Python 3.11+.
* SSL errors while downloading SciSpacy models may occur on some networks. Use a stable connection.
* Ensure the virtual environment is activated before running commands.

---

## Working Versions Table

| Package        | Version |
| -------------- | ------- |
| Python         | 3.11.9  |
| Django         | 4.1.7   |
| Spacy          | 3.4.4   |
| SciSpacy       | 0.6.2   |
| en_core_sci_md | 0.5.1   |
| Pip            | 25.3    |
| Numpy          | 1.24.2  |
| Pandas         | 1.5.3   |
| Thinc          | 8.1.12  |
| Wasabi         | 1.1.1   |

---

This README captures all the steps we followed, dependency resolutions, and working versions — perfect for GitHub tracking.

```

---

cd C:\Users\Admin\Documents\Doctor-recommendation-system\HospitalManagement
venv\Scripts\activate
python manage.py runserver



