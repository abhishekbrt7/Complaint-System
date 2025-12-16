# Complaint Management System

A simple, straightforward Java desktop app for handling complaints. Users can file complaints, track them, and admins can manage everything from one central dashboard.

## What You Can Do

- **File a Complaint** - Submit your issue, pick a department, and describe what's wrong
- **Track Your Complaint** - Enter your complaint number anytime to see where things stand
- **Admin Dashboard** - See all complaints in one place, add solutions, and keep things organized
- **View All Reports** - Get a complete overview of every complaint in the system
- **Auto-Save** - Everything gets saved automatically, no worries about losing data

## What You Need

- Java 8 or newer

## Getting Started

### The Easy Way (Recommended)

**On Windows:**
```cmd
build.bat
java -cp bin CGClient
```

**On Mac/Linux:**
```bash
bash build.sh
java -cp bin CGClient
```

### If You're Cloning from GitHub

**Mac/Linux:**
```bash
cd Complaint-Management-System
bash build.sh
java -cp bin CGClient
```

**Windows:**
```cmd
cd Complaint-Management-System
build.bat
java -cp bin CGClient
```

### Manual Build (If Scripts Don't Work)

```bash
mkdir bin
javac -source 1.8 -target 1.8 -d bin src/*.java
java -cp bin CGClient
```

## How to Use the App

1. **Submit a Complaint** - Hit button 1, pick which department your complaint is about, then explain what the issue is
2. **Check Status** - Press button 2, put in your complaint number, and you'll see if someone's working on it or if there's already a solution
3. **Admin Panel** - Click button 3 and enter the password to see every complaint. You can review them and add solutions
4. **See the Report** - Click button 4 to view a summary of all complaints ever filed

## Admin Login

Need to access the admin panel? Here's the password:
- **Password:** `implementer`

## What's Inside

```
Complaint-Management-System/
├── src/                     (Source code)
│   ├── CGClient.java        (Where everything starts)
│   ├── ComplaintGUI.java    (Main menu you see)
│   ├── compRegister.java    (Complaint form)
│   ├── compStatus.java      (Status lookup)
│   ├── compCheck.java       (Admin panel)
│   ├── compReport.java      (Report view)
│   ├── compFile.java        (Saves your data)
│   └── complaint.java       (Complaint object)
├── bin/                     (Compiled Java files)
├── build.sh                 (Build script for Mac/Linux)
├── build.bat                (Build script for Windows)
├── run.sh                   (Quick run for Mac/Linux)
├── run.bat                  (Quick run for Windows)
└── README.md                (This file)
```

## Behind the Scenes

Here's how it all works:

- **Data Storage** - Your complaints are saved to a file automatically, no database needed
- **Unique Numbers** - Every complaint gets its own ID so you can track it
- **Admin Review** - Admins can see all complaints, add notes and solutions
- **Status Updates** - When a solution is added, it shows up when you check your complaint status

## Quick Notes

- **Super Simple** - No databases, no servers, just run it and go
- **Works Everywhere** - Runs on Windows, Mac, and Linux the exact same way
- **Ready to Roll** - Just build and run, everything's included

