# 🐍 Setting Up a Python Virtual Environment on Windows

This guide explains how to create and use a Python virtual environment on **Windows** to run your Python project safely and cleanly.

---

## 📋 Requirements
- Windows 10 or later  
- [Python 3.x](https://www.python.org/downloads/) installed  
  - Make sure to check **“Add Python to PATH”** during installation  
- Command Prompt or PowerShell  

---

## ⚙️ 1. Check Your Python Installation
Open **Command Prompt** or **PowerShell** and run:
```bash
python --version
````

If you see something like:

```
Python 3.11.6
```

then Python is correctly installed.

---

## 📁 2. Navigate to Your Project Folder

Go to your project directory using:

```bash
cd path\to\your\project
```

Example:

```bash
cd C:\Users\YourName\Documents\my_project
```

---

## 🧱 3. Create a Virtual Environment

Run the following command:

```bash
python -m venv venv
```

This will create a new folder called **`venv`** inside your project.
It contains a self-contained Python environment for your project only.

---

## 🚀 4. Activate the Environment

To activate the environment, run:

```bash
source venv\Scripts\activate
```

If it worked, you’ll see `(venv)` appear before your command prompt, for example:

```
(venv) C:\Users\YourName\Documents\my_project>
```

---

## 📦 5. Install Packages

Once activated, install any Python libraries you need:

```bash
pip install requests
```

You can save all installed packages to a `requirements.txt` file:

```bash
pip freeze > requirements.txt
```

To install them again later (for example, on another machine):

```bash
pip install -r requirements.txt
```

---

## 🧑‍💻 6. Run Your Python Code

To run a Python file:

```bash
python my_script.py
```

Or to open the interactive Python shell:

```bash
python
```

---

## 🧹 7. Deactivate When Done

When you’re finished working, deactivate the environment with:

```bash
deactivate
```

Your prompt should return to normal.

---

## 🧠 Tips

* Each project should have its own virtual environment.
* Never commit the `venv/` folder to Git — add it to your `.gitignore`.
* You can reactivate your environment any time by running:

  ```bash
  venv\Scripts\activate
  ```

---

✅ You’re now ready to work safely in your own Python environment on Windows!

```

---

Would you like me to make a version formatted for **Markdown display on GitHub** (with icons, better spacing, and syntax highlighting)?
```
