# IAS Login System

This guide shows how to start the app on **Windows** or **macOS** and open it in your browser.

## 1. Open the project folder

In VS Code, open the `IAS-LOGINPAGE` folder that contains `run.py` and the `login`, `static`, and `templates` folders. Open a terminal in VS Code (**Terminal > New Terminal**).

Make sure the terminal is in that folder. The folder should contain `run.py`. If needed, change to it with `cd`:

Windows example:

```powershell
cd path\to\IAS-LOGINPAGE
```

macOS example:

```bash
cd /path/to/IAS-LOGINPAGE
```

## 2. Start the app

Run the command for your computer:

**Windows** (PowerShell or Command Prompt):

```powershell
py -3 run.py
```

**macOS** (Terminal):

```bash
python3 run.py
```

On the first run, the launcher creates a `.venv` environment and installs the required packages. This needs an internet connection. Wait until the terminal says the app is starting.

## 3. Open the app

In your browser, go to:

<http://127.0.0.1:5000>

To make an account, choose the **Create account** link on the sign-in page. Usernames must be 3 to 80 characters and may use letters, numbers, dots, underscores, and hyphens. Passwords must be at least 12 characters.

Keep the terminal open while using the app. To stop it, click the terminal and press **Ctrl+C**.

## If it does not start

- **`py` is not recognized (Windows):** install Python 3 and enable the option to add Python to PATH, then reopen VS Code.
- **`python3` is not found (macOS):** install Python 3, then reopen Terminal or VS Code.
- **The address does not load:** check that the terminal still shows the server running. If it reports port 5000 is busy, stop the other server with **Ctrl+C** before starting this one.
- **Packages fail to install:** check your internet connection and run the startup command again from the folder containing `run.py`.

## Project files

- `run.py` starts the app and prepares its Python environment.
- `login/app.py` contains the Flask routes and login logic.
- `login/requirements.txt` lists the Python packages.
- `login/users.db` stores account records.
- `templates/` and `static/` contain the pages and their styles/scripts.

This launcher is for local development. Do not use Flask's development server to host the app publicly.
