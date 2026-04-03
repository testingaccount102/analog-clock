# Analog EST Clock - Design Spec

## Overview
A minimal analog clock displaying Eastern Standard Time (EST) in a desktop GUI window.

## Architecture
Single-file Python application using tkinter (Python's built-in GUI library). No external dependencies required.

## Components

### Clock Window
- Size: 400x400 pixels
- Title: "EST Analog Clock"
- Resizable: No
- Background: Light gray

### Clock Face
- White circle with black outline
- Radius: 150 pixels
- Centered in window

### Hour Markers
- 12 tick marks around the face
- Cardinal markers (12, 3, 6, 9): 15 pixels long, 3 pixels wide
- Other markers: 10 pixels long, 2 pixels wide
- All black color

### Clock Hands
- **Hour hand**: 60 pixels long, 6 pixels wide, black
- **Minute hand**: 90 pixels long, 4 pixels wide, black
- **Second hand**: 110 pixels long, 2 pixels wide, red

## Time Logic
- Convert local system time to UTC
- Apply EST offset (-5 hours from UTC)
- Calculate hand angles:
  - Second angle: `seconds * 6` degrees
  - Minute angle: `minutes * 6 + seconds * 0.1` degrees
  - Hour angle: `hours % 12 * 30 + minutes * 0.5` degrees

## Update Cycle
- Refresh rate: 1000ms (1 second)
- Using tkinter's `after()` method for non-blocking updates

## Files
- `clock.py` - Main application (~80 lines)
- `README.md` - Running instructions
- `.gitignore` - Python gitignore template

## GitHub Repository
- URL: https://github.com/testingaccount102
- Will create new repository for this project