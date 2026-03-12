# Unsupervised Machine Learning for Managing Safety Accidents in Railway Stations

A Django web application that uses unsupervised machine learning techniques to analyze and predict safety accidents at railway stations. Based on the IEEE Transaction on Machine Learning (Volume 11, Issue Date: 05 April 2023).

## Project Overview

The system has two user roles:

- **Remote User** -- Register, log in, view profile, and submit railway station data to predict accident types (Safety Accident / No Safety Accident).
- **Service Provider (Admin)** -- Log in as admin, view registered users, train ML models, view prediction ratios and accuracy charts, inspect prediction details, and download predicted datasets as Excel files.

### ML Algorithms Used

The application trains and evaluates an ensemble (Voting Classifier) of six models:

| Algorithm                    | Type           |
|------------------------------|----------------|
| K-Nearest Neighbors (KNN)    | Instance-based |
| Decision Tree                | Tree-based     |
| Naive Bayes (Multinomial)    | Probabilistic  |
| SVM (Linear)                 | Linear         |
| Logistic Regression          | Linear         |
| Gradient Boosting Classifier | Ensemble       |

## Prerequisites

- **Python 3.9+**
- **MySQL 5.7+** (or 8.x / 9.x)
- **Homebrew** (macOS), **apt** (Linux), or **MySQL Installer** (Windows)

## Getting Started

### 1. Clone / Download the Project

Place the project folder at your desired location. All commands below assume you are in the project root:

```bash
cd path/to/project
```

### 2. Create a Virtual Environment

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows (Command Prompt):**

```cmd
python -m venv venv
venv\Scripts\activate
```

**Windows (PowerShell):**

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

### 3. Install Python Dependencies

```bash
pip3 install --upgrade pip
pip3 install django pymysql pandas scikit-learn xlwt
```

> **Note:** This project uses [PyMySQL](https://github.com/PyMySQL/PyMySQL) as the MySQL database adapter instead of `mysqlclient`. PyMySQL is a pure-Python driver and does not require MySQL C libraries to be installed.

### 4. Install and Start MySQL

**macOS (Homebrew):**

```bash
brew install mysql
brew services start mysql
```

**Ubuntu / Debian:**

```bash
sudo apt update && sudo apt install mysql-server
sudo systemctl start mysql
```

**Windows:**

Download and run the [MySQL Installer](https://dev.mysql.com/downloads/installer/). During setup, choose **MySQL Server** and keep the default port (3306). When prompted, set a root password (or leave it empty for local development). After installation, MySQL runs as a Windows service automatically. You can also start/stop it manually:

```cmd
net start mysql
net stop mysql
```

By default, MySQL is installed with a root user and no password. If your setup differs, update the credentials in `railway_safety/settings.py`:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'railway_safety',
        'USER': 'root',
        'PASSWORD': '',
        'HOST': '127.0.0.1',
        'PORT': '3306',
    }
}
```

### 5. Create the Database

**Option A -- Fresh database (recommended for first run):**

```bash
mysql -u root -e "CREATE DATABASE IF NOT EXISTS railway_safety;"
```

**Option B -- Import the included SQL dump (includes sample data):**

macOS / Linux:

```bash
mysql -u root < database/railway_safety.sql
```

Windows:

```cmd
mysql -u root -p < database\railway_safety.sql
```

### 6. Run Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Start the Development Server

```bash
python main.py runserver
```

The application will be available at **http://127.0.0.1:8000/**.

## Usage Guide

### Remote User

1. Open http://127.0.0.1:8000/ -- this is the login page.
2. Click **Register** to create a new account (username, email, password, phone, country, state, city, address, gender).
3. Log in with your credentials.
4. **View Your Profile** -- see your registered details.
5. **Predict Accident Type** -- fill in railway station parameters (RID, Location, Latitude, Longitude, passengers/day, trains passing, etc.) and submit to get a prediction: *Safety Accident* or *No Safety Accident*.

### Service Provider (Admin)

1. Navigate to http://127.0.0.1:8000/serviceproviderlogin/
2. Log in with username: `Admin`, password: `Admin`.
3. Available actions:
   - **View Remote Users** -- list all registered users.
   - **Train Model** -- train all six ML classifiers and view their accuracy scores.
   - **View Predicted Accident Type Ratio** -- see the ratio of Safety vs No Safety predictions.
   - **View Predicted Accident Type Details** -- inspect all individual predictions.
   - **Download Predicted DataSets** -- export predictions as an Excel (.xls) file.
   - **Charts** -- visualize detection ratios and model accuracy as charts.

## Project Structure

```
├── manage.py                          # Django management script
├── datasets.csv                       # Training dataset (1517 records)
├── database/
│   └── railway_safety.sql                 # SQL dump with sample data
├── railway_safety/                    # Django project settings
│   ├── __init__.py                    # PyMySQL initialization
│   ├── settings.py                    # Project configuration
│   ├── urls.py                        # URL routing
│   └── wsgi.py                        # WSGI entry point
├── remote_user/                       # Remote User app
│   ├── models.py                      # User, prediction, accuracy models
│   ├── views.py                       # Login, register, predict views
│   ├── forms.py
│   └── migrations/
├── service_provider/                  # Service Provider (Admin) app
│   ├── models.py
│   └── views.py                       # Admin dashboard, training, charts
├── templates/
│   ├── remote_user/                   # Remote User templates
│   │   ├── login.html
│   │   ├── register.html
│   │   ├── view_your_profile.html
│   │   ├── predict_accident_type.html
│   │   └── header.html
│   └── service_provider/             # Service Provider templates
│       ├── serviceproviderlogin.html
│       ├── view_remote_users.html
│       ├── train_model.html
│       ├── view_predicted_accident_type_ratio.html
│       ├── view_predicted_accident_type_details.html
│       ├── download_predicted_datasets.html
│       ├── charts.html / charts1.html
│       ├── likeschart.html
│       └── header.html
├── static/
│   └── images/                        # Static assets (backgrounds, banner)
└── venv/                              # Virtual environment (not committed)
```

## Dataset

The training data (`datasets.csv`) contains 1517 railway station records with the following features:

| Field                      | Description                          |
|----------------------------|--------------------------------------|
| RID                        | Record / connection identifier       |
| Location                   | Station city name                    |
| Latitude / Longitude       | Geographic coordinates               |
| Avgpassengersperday        | Average daily passengers             |
| Nooftrainspassing          | Number of trains passing             |
| Nooftrainsstopping         | Number of trains stopping            |
| Noofplatforms              | Number of platforms                  |
| Nooftracks                 | Number of tracks                     |
| Trainhaltingtime           | Average train halting time           |
| Avgtrainspeed              | Average train speed                  |
| Averageaccidentspermonth   | Monthly accident average             |
| population                 | City population                      |
| PhysicalEnvironment        | Environment type (Pedestrian, Road, Lineside) |
| DateTime                   | Date and time of record              |
| Label                      | 0 = Safety Accident, 1 = No Safety Accident |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `mysql_config not found` when installing `mysqlclient` | Use `pymysql` instead. Make sure `railway_safety/__init__.py` contains `import pymysql; pymysql.install_as_MySQLdb()`. |
| `OperationalError: (2003, "Can't connect to MySQL")` | Ensure MySQL is running: `brew services start mysql` (macOS), `sudo systemctl start mysql` (Linux), or `net start mysql` (Windows). |
| `OperationalError: (1049, "Unknown database")` | Create the database: `mysql -u root -e "CREATE DATABASE railway_safety;"` |
| `Permission denied` when creating venv | macOS/Linux: `chmod -R u+w .` -- Windows: run Command Prompt as Administrator. |
| Port 8000 already in use | macOS/Linux: `lsof -ti:8000 \| xargs kill -9` -- Windows: `netstat -ano \| findstr :8000` then `taskkill /PID <pid> /F`. |
| `ModuleNotFoundError: No module named 'pandas'` | Activate venv and install: `pip install pandas scikit-learn xlwt` |
| `Activate.ps1 cannot be loaded` (Windows PowerShell) | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` then try again. |
