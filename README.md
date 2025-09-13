# Library_management_system
A Django REST Framework based Library Management System that manages books, users, and transactions. Features include book issue/return, authentication, and admin dashboard. Exposes REST APIs testable with Postman, making it easy to integrate and manage library records digitally.

## 📌 Prerequisites (Installation Tools)

Before running the project, ensure you have the following installed:

- [Python 3.9+](https://www.python.org/downloads/)  
- [Git](https://git-scm.com/downloads)  
- [SQLite](https://www.sqlite.org/download.html) (default database, no extra setup required)  
- [VS Code](https://code.visualstudio.com/) or any Python IDE (optional but recommended)  

*(If you plan to use MySQL/PostgreSQL instead of SQLite, make sure to install and configure it separately.)*

---

## 🚀 Features
- User authentication & registration  
- Add, update, delete books  
- Issue and return functionality  
- REST API endpoints with Django REST Framework  
- Admin panel for library management  

---

## 🛠️ Tech Stack
- **Backend:** Django, Django REST Framework  
- **Database:** SQLite (default), supports MySQL/PostgreSQL  
- **Language:** Python 3.x  


#Create And Active Virtual Enviroment Using Terminal of VsCode
# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Linux/Mac)
source venv/bin/activate

#installation of modules
pip install -r requirements.txt
pip freeze > requirements.txt


#Apply Migrantion
python manage.py makemigrations
python manage.py migrate

#create super user
python manage.py createsuperuser

#run the development server
python manage.py runserver


