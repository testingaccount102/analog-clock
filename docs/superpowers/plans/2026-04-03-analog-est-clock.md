# Analog EST Clock Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a minimal analog clock GUI displaying Eastern Standard Time (EST).

**Architecture:** Single-file Python tkinter application that draws a clock face with hands, calculates EST from system time, and updates every second.

**Tech Stack:** Python 3, tkinter (built-in), datetime module

---

## File Structure

| File | Purpose |
|------|---------|
| `clock.py` | Main application - GUI setup, clock drawing, time logic |
| `README.md` | Instructions for running the clock |
| `.gitignore` | Python gitignore template |

---

### Task 1: Create the main clock application

**Files:**
- Create: `clock.py`

- [ ] **Step 1: Write the clock application**

```python
import tkinter as tk
from datetime import datetime, timezone, timedelta

class ESTClock:
    def __init__(self, root):
        self.root = root
        self.root.title("EST Analog Clock")
        self.root.geometry("400x400")
        self.root.resizable(False, False)
        self.root.configure(bg="#f0f0f0")

        # Canvas for drawing
        self.canvas = tk.Canvas(root, width=400, height=400, bg="#f0f0f0", highlightthickness=0)
        self.canvas.pack()

        # Clock center and radius
        self.cx = 200
        self.cy = 200
        self.radius = 150

        # Start the clock
        self.update_clock()

    def get_est_time(self):
        """Get current time in EST (UTC-5)."""
        utc_now = datetime.now(timezone.utc)
        est_offset = timedelta(hours=-5)
        est_time = utc_now + est_offset
        return est_time.time()

    def draw_clock_face(self):
        """Draw the clock face with hour markers."""
        # Clear canvas
        self.canvas.delete("all")

        # Draw white circle with black outline
        self.canvas.create_oval(
            self.cx - self.radius, self.cy - self.radius,
            self.cx + self.radius, self.cy + self.radius,
            fill="white", outline="black", width=3
        )

        # Draw hour markers
        for i in range(12):
            angle = i * 30 - 90  # 0 degrees at 12 o'clock
            import math
            rad = math.radians(angle)

            # Cardinal markers (12, 3, 6, 9) are longer and thicker
            if i % 3 == 0:
                inner_r = self.radius - 15
                width = 3
            else:
                inner_r = self.radius - 10
                width = 2

            x1 = self.cx + inner_r * math.cos(rad)
            y1 = self.cy + inner_r * math.sin(rad)
            x2 = self.cx + self.radius * math.cos(rad)
            y2 = self.cy + self.radius * math.sin(rad)

            self.canvas.create_line(x1, y1, x2, y2, fill="black", width=width)

    def draw_hands(self, hours, minutes, seconds):
        """Draw the clock hands at given positions."""
        import math

        # Second hand (red, thin, long)
        sec_angle = math.radians(seconds * 6 - 90)
        sec_x = self.cx + 110 * math.cos(sec_angle)
        sec_y = self.cy + 110 * math.sin(sec_angle)
        self.canvas.create_line(self.cx, self.cy, sec_x, sec_y, fill="red", width=2)

        # Minute hand (black, medium)
        min_angle = math.radians(minutes * 6 + seconds * 0.1 - 90)
        min_x = self.cx + 90 * math.cos(min_angle)
        min_y = self.cy + 90 * math.sin(min_angle)
        self.canvas.create_line(self.cx, self.cy, min_x, min_y, fill="black", width=4)

        # Hour hand (black, short, thick)
        hour_angle = math.radians((hours % 12) * 30 + minutes * 0.5 - 90)
        hour_x = self.cx + 60 * math.cos(hour_angle)
        hour_y = self.cy + 60 * math.sin(hour_angle)
        self.canvas.create_line(self.cx, self.cy, hour_x, hour_y, fill="black", width=6)

        # Center dot
        self.canvas.create_oval(self.cx - 5, self.cy - 5, self.cx + 5, self.cy + 5, fill="black")

    def update_clock(self):
        """Update the clock display every second."""
        est_time = self.get_est_time()
        hours = est_time.hour
        minutes = est_time.minute
        seconds = est_time.second

        self.draw_clock_face()
        self.draw_hands(hours, minutes, seconds)

        # Schedule next update in 1000ms
        self.root.after(1000, self.update_clock)


if __name__ == "__main__":
    root = tk.Tk()
    clock = ESTClock(root)
    root.mainloop()
```

- [ ] **Step 2: Test the clock runs without errors**

Run: `python clock.py`
Expected: A window opens showing an analog clock with moving hands

- [ ] **Step 3: Commit the clock application**

```bash
git init
git add clock.py
git commit -m "feat: add EST analog clock application"
```

---

### Task 2: Create README with instructions

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write the README**

```markdown
# EST Analog Clock

A minimal analog clock displaying Eastern Standard Time (EST) in a desktop GUI window.

## Requirements

- Python 3.x (tkinter is included with Python)

## Running the Clock

```bash
python clock.py
```

A window will open showing an analog clock face with:
- Black hour and minute hands
- Red second hand
- Hour markers around the face

The clock displays EST (UTC-5) regardless of your local timezone.

## Features

- Classic white clock face with black outline
- Cardinal hour markers (12, 3, 6, 9) are emphasized
- Smooth hand movement updating every second
- Lightweight - no external dependencies
```

- [ ] **Step 2: Commit the README**

```bash
git add README.md
git commit -m "docs: add README with running instructions"
```

---

### Task 3: Add Python gitignore

**Files:**
- Create: `.gitignore`

- [ ] **Step 1: Create the gitignore**

```
# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]
*$py.class

# C extensions
*.so

# Distribution / packaging
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# PyInstaller
*.manifest
*.spec

# Installer logs
pip-log.txt
pip-delete-this-directory.txt

# Unit test / coverage reports
htmlcov/
.tox/
.coverage
.coverage.*
.cache
nosetests.xml
coverage.xml
*.cover
.hypothesis/
.pytest_cache/

# Translations
*.mo
*.pot

# Environments
.env
.venv
env/
venv/
ENV/
env.bak/
venv.bak/

# IDE
.idea/
.vscode/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db
```

- [ ] **Step 2: Commit the gitignore**

```bash
git add .gitignore
git commit -m "chore: add Python gitignore"
```

---

### Task 4: Push to GitHub

**Files:**
- None (git operations)

- [ ] **Step 1: Create GitHub repository and push**

```bash
git remote add origin https://github.com/testingaccount102/est-analog-clock.git
git branch -M main
git push -u origin main
```

Note: If the repository doesn't exist, create it first via GitHub CLI:
```bash
gh repo create est-analog-clock --public --remote=origin
git push -u origin main
```

---

## Self-Review Checklist

- [x] Spec coverage: All components from spec implemented
- [x] No placeholders: All code is complete
- [x] Type consistency: N/A - single file, no shared types