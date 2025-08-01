# 🛒 Sales and Inventory Management System

A Django-based web application to manage product sales, inventory tracking, and basic business operations. Designed for small to medium businesses.

---

## ⚙️ Tech Stack

- **Backend**: Django (Python)
- **Database**: PostgreSQL (or SQLite for testing)
- **Frontend**: HTML, CSS, JavaScript, Bootstrap
- **Version Control**: Git & GitHub

---

## ✅ Features

- User Authentication (Login/Register)
- Add/Edit/Delete Products
- Record and Track Sales
- Inventory Stock Management
- Admin Dashboard
- Responsive UI with Bootstrap

---

## 🚀 How to Run the Project Locally

```bash
# Step 1: Clone the repository
git clone https://github.com/avinashgautam898/sales-inventory-management.git
cd sales-inventory-management

# Step 2: Create and activate virtual environment (optional but recommended)
python -m venv env
source env/bin/activate  # On Windows use: env\Scripts\activate

# Step 3: Install requirements
pip install -r requirements.txt

# Step 4: Apply migrations and run the server
python manage.py migrate
python manage.py runserver
