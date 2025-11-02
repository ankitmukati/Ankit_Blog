# 📰 Ankit Blog

A simple and responsive blogging website built with **Django**, where users can read, create, and manage blog posts easily.

---

## 🚀 Features
- User registration and login system (with authentication)
- Create, edit, and delete blog posts
- Responsive UI using Bootstrap
- Comment system (optional)
- Admin panel for managing posts and users

---

## 🛠️ Tech Stack
- **Backend:** Django (Python)
- **Frontend:** HTML, CSS, Bootstrap
- **Database:** SQLite / MySQL
- **Version Control:** Git & GitHub

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally:

```bash
# Step 1: Clone this repository
git clone https://github.com/your-username/Ankit_Blog.git

# Step 2: Go inside the project folder
cd Ankit_Blog

# Step 3: Create a virtual environment
python -m venv .env

# Step 4: Activate the virtual environment
# For Windows:
.env\Scripts\activate
# For Mac/Linux:
source .env/bin/activate

# Step 5: Install dependencies
pip install -r requirements.txt

# Step 6: Apply migrations
python manage.py migrate

# Step 7: Run the development server
python manage.py runserver
