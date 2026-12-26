 # Hello / Goodbye Tkinter App

A simple desktop application built with Python and Tkinter that lets the user choose between saying "Hello" or "Goodbye".

## Features

- Displays a label with the text "Choose one"
- **Say hello** button → changes the label to "Hello World"
- **Say goodbye** button → changes the label to "Goodbye" and closes the window after 2 seconds

## Requirements

- Python 3.x
- Tkinter (included with most Python installations)

## How to Run

1. Make sure you have Python installed.
2. Save the code as `main.py` (or any name you prefer).
3. Run the application:

```bash
python main.py

Project Structure

.
├── main.py          # Main application file
└── README.md        # This file

Code Overview

The application is structured as a class that inherits from tk.Tk:

    __init__(): Creates the window, label, and buttons
    say_hello(): Updates the label text to "Hello World"
    say_goodbye(): Updates the label text to "Goodbye" and schedules the window to close after 2 seconds


License

This project is free to use and modify.
