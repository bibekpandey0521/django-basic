# Employee Management System

A Django-based application for managing employee records, including personal details, contact information, and profile images.

## 📋 Features
*   **Employee Profiles**: Store names, designations, and contact info.
*   **Unique Emails**: Built-in validation to prevent duplicate email entries.
*   **Photo Support**: Uses Django's `ImageField` for profile pictures.
*   **Auto-Tracking**: Automatically records when entries are created or updated.

## 🏗️ Model Structure
The `Employee` model consists of the following fields:


| Field | Type | Attributes |
| :--- | :--- | :--- |
| **first_name** | CharField | max_length=100 |
| **last_name** | CharField | max_length=100 |
| **photo** | ImageField | upload_to='images' |
| **designation** | CharField | max_length=100 |
| **email_address** | EmailField | unique=True |
| **phone_number** | CharField | blank=True |
| **created_at** | DateTimeField | auto_now_add=True |
| **updated_at** | DateTimeField | auto_now=True |

## 🛠️ Installation

1. **Clone the project:**
   ```bash
   git clone <your-repository-url>
   cd <your-project-folder>
   ```

2. **Setup Virtual Environment:**
   ```bash
   python -m venv venv
   # Windows:
   venv\(\Scripts\activate\)
   # Mac/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies:**
   ```bash
   pip install django pillow
   ```

4. **Apply Migrations:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Run the Server:**
   ```bash
   python manage.py runserver
   ```

---
*Note: Make sure to configure `MEDIA_URL` and `MEDIA_ROOT` in your settings.py to view uploaded employee photos.*
