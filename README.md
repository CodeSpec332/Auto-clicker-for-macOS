## Features

* Modern browser-based interface
* Adjustable click interval (50 ms to 5000 ms)
* Left click, right click, and double click modes
* Custom click limit or unlimited clicking
* Real-time click counter
* Emergency stop using PyAutoGUI's fail-safe feature (move the cursor to the top-left corner)
* Low CPU usage thanks to optimized threading
* Runs entirely on your local machine

## Requirements

* Python 3.8+
* PyAutoGUI

Install dependencies:

```bash
pip install pyautogui
```

## Usage

Run the application:

```bash
python3 auto_clicker.py
```

Your default browser will automatically open the local control panel.

## How It Works

The application starts a lightweight local HTTP server and serves a built-in web interface. User actions are sent to the Python backend, which controls mouse clicks through PyAutoGUI.

This approach avoids common Tkinter compatibility issues on macOS while keeping the application simple and portable.

## Safety

PyAutoGUI's fail-safe is enabled by default. To stop the auto clicker instantly, move your mouse cursor to the upper-left corner of the screen.

## Disclaimer

This software is intended for educational and personal automation purposes only. Users are responsible for complying with the terms of service of any software, website, or game where it may be used.

## License

MIT License
