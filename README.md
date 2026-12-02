
<!-- ===================== HEADER ===================== -->

<p align="center">
  <img src="logo.png" alt="PLC Raspberry Pi OCR Inspection System" width="170">
</p>

<h1 align="center">PLC–Raspberry Pi OCR Inspection System</h1>

<p align="center">
  <strong>Industrial Vision · OCR Inspection · Embedded Systems · PLC Communication</strong>
</p>

<p align="center">
  A Raspberry Pi-based industrial inspection application combining
  real-time camera vision, OCR text verification, and PLC communication
  through Modbus TCP.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-Embedded%20Linux-C51A4A?logo=raspberrypi&logoColor=white">
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?logo=opencv&logoColor=white">
  <img src="https://img.shields.io/badge/OCR-Tesseract-blue">
  <img src="https://img.shields.io/badge/Communication-Modbus%20TCP-orange">
  <img src="https://img.shields.io/badge/GUI-Tkinter%20%7C%20ttkbootstrap-7952B3">
</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#system-architecture">Architecture</a> •
  <a href="#features">Features</a> •
  <a href="#technologies">Technologies</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a>
</p>

---

##  Overview

The **PLC–Raspberry Pi OCR Inspection System** is an embedded vision application developed to perform automated text inspection in an industrial environment.

The Raspberry Pi operates as an intelligent inspection unit, providing a graphical interface for camera monitoring, image processing, OCR recognition, and inspection result visualization.

Using OpenCV and Tesseract OCR, the system captures product images, extracts text from a predefined Region of Interest (ROI), and compares the recognized characters with an expected reference.

Communication between the Raspberry Pi and the Programmable Logic Controller (PLC) is established through **Modbus TCP**, allowing the PLC to send inspection references and start commands while receiving the final inspection status.

The system provides two main inspection results:

- **OK:** The detected text matches the expected reference.
- **NOK:** The detected text does not match the expected reference.

### System Components

| Component | Responsibility |
|:---|:---|
| PLC | Controls the automation process and inspection sequence |
| Raspberry Pi | Executes image processing, OCR and communication |
| Camera | Captures product images and printed information |
| GUI | Displays the camera feed, references and inspection results |

---

## System Architecture

The system follows a modular architecture in which the PLC manages the inspection sequence and the Raspberry Pi performs the vision-based verification.

```mermaid
flowchart TD
    A["PLC Controller"] -->|"Modbus TCP: Reference + Start"| B["Raspberry Pi"]
    B --> C["Python GUI"]
    C --> D["Camera Acquisition - OpenCV"]
    D --> E["Region of Interest (ROI)"]
    E --> F["Image Processing"]
    F --> G["Tesseract OCR"]
    G --> H["Text Normalization"]
    H --> I["Reference Comparison"]
    I --> J{"Inspection Result"}
    J -->|"Match"| K["OK"]
    J -->|"No Match"| L["NOK"]
    K --> M["Send Result via Modbus TCP"]
    L --> M
    M --> A
```

### Inspection Workflow

1. The PLC selects an inspection reference.
2. The PLC sends the reference and start command to the Raspberry Pi.
3. The camera captures the product image.
4. The application extracts the configured ROI.
5. Tesseract OCR recognizes the text.
6. The detected text is normalized and compared with the expected reference.
7. The application generates an OK or NOK result.
8. The result is transmitted to the PLC through Modbus TCP.

---

## Features

### Camera & Image Processing
- Real-time camera streaming using OpenCV.
- Background camera acquisition.
- USB webcam and compatible camera support.
- Configurable Region of Interest (ROI).
- Responsive camera preview.
- Display optimization for 800 × 480 screens.

### OCR & Text Inspection
- Text recognition using Tesseract OCR.
- ROI-based text extraction.
- Automatic comparison with predefined references.
- Text normalization to handle common OCR character confusions.
- Automatic OK/NOK inspection decision.

### Reference Management
- Add, edit and delete inspection references.
- Configure expected text for each reference.
- Define an individual ROI for each reference.
- Store inspection configurations in `references.json`.
- Maintain OK and NOK inspection counters.

### PLC Communication
- Modbus TCP communication.
- Receive inspection references from the PLC.
- Receive inspection start commands.
- Transmit inspection results to the PLC.
- Display PLC connection status.
- Enable or disable communication through the GUI.

### Graphical User Interface
- Tkinter and ttkbootstrap interface.
- Dynamic theme selection.
- Full-screen industrial display mode.
- Touchscreen-friendly interface.
- Integrated virtual keyboard.
- Dedicated reference management and settings windows.

---

## Technologies

| Technology | Purpose |
|:---|:---|
| Python | Main application development |
| Raspberry Pi | Embedded processing platform |
| Tkinter | Graphical user interface |
| ttkbootstrap | GUI styling and themes |
| OpenCV | Camera acquisition and image processing |
| Tesseract OCR | Optical character recognition |
| Pytesseract | Python interface for Tesseract |
| Pillow | Image conversion and display |
| NumPy | Image-processing operations |
| PyModbus | Modbus TCP communication |
| JSON | Inspection reference storage |

---

## Hardware Requirements

- Raspberry Pi with compatible Python support.
- USB webcam or compatible Raspberry Pi camera.
- PLC supporting Modbus TCP.
- Ethernet connection between the PLC and Raspberry Pi.
- Display or touchscreen.
- Suitable power supply.

## Software Requirements

- Raspberry Pi OS or compatible Linux distribution.
- Python 3.
- Tesseract OCR engine.
- Required Python packages listed in `requirements.txt`.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/hadil-ftini/Gui_Ocr.git
cd Gui_Ocr
```

### 2. Install Tesseract OCR

On Raspberry Pi OS:

```bash
sudo apt update
sudo apt install tesseract-ocr
```

Verify the installation:

```bash
tesseract --version
```

### 3. Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install Python Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## PLC Configuration

The application communicates with the PLC through Modbus TCP.

In `main.py`, the Modbus manager is initialized using:

```python
self.modbus_manager = mm.ModbusManager(
    host="127.0.0.1",
    port=5502
)
```

For communication with a physical PLC, update the host address and port according to the PLC network configuration.

Example:

```python
self.modbus_manager = mm.ModbusManager(
    host="192.168.1.10",
    port=502
)
```

**Note:** The IP address and port above are examples. Configure the actual PLC IP address, Modbus TCP port and register mapping before running the system.

---

## Running the Application

Activate the virtual environment if it is not already active:

```bash
source .venv/bin/activate
```

Launch the application:

```bash
python main.py
```

---

## How to Use

1. Launch the application on the Raspberry Pi.
2. Verify the camera feed and PLC connection status.
3. Open the reference management interface.
4. Create a reference by entering its name and expected text.
5. Select the corresponding ROI on the camera preview.
6. Save the inspection configuration.
7. Select a reference manually or receive it from the PLC.
8. Start the inspection manually or through the PLC command.
9. View the OCR recognition and inspection result.
10. The application transmits the final OK/NOK status to the PLC.

---

## Project Structure

```text
Gui_Ocr/
│
├── main.py                 # Main GUI and application logic
├── camera_module.py        # Camera acquisition and OCR processing
├── theme_module.py         # GUI theme management
├── modbus_manager.py       # PLC communication module
├── requirements.txt        # Python dependencies
├── references.json         # Inspection references and counters
├── logo.png                # Project logo
└── README.md               # Project documentation
```

### Module Description

| File | Description |
|:---|:---|
| `main.py` | Main application, GUI, background workers and workflow |
| `camera_module.py` | Camera acquisition, ROI processing and OCR verification |
| `theme_module.py` | Theme configuration and management |
| `modbus_manager.py` | Modbus TCP communication and inspection result handling |
| `references.json` | Expected text, ROI coordinates and inspection counters |

> **Important:** Ensure that `modbus_manager.py` is included in the repository. The current `main.py` imports this module and requires the `ModbusManager`, `RESULT_OK`, `RESULT_NOK` and `RESULT_IDLE` interfaces.

---

## Future Improvements

- Dedicated PLC communication configuration screen.
- Support for additional OCR languages.
- Configurable OCR recognition parameters.
- Inspection history and exportable reports.
- Advanced camera configuration.
- Automatic communication recovery and diagnostics.
- Automatic application startup using Linux systemd services.

---

## Author

<p align="center">
  <strong>Hadil Ftini</strong><br>
  Electrical Engineering Student | Embedded Systems | Robotics | IoT
</p>

<p align="center">
  <a href="https://github.com/hadil-ftini">GitHub</a> •
  <a href="https://www.linkedin.com/in/ftini-hadil/">LinkedIn</a> •
  <a href="https://hadil-ftini.github.io/">Portfolio</a>
</p>

<p align="center">
  <sub>Developed for embedded vision and industrial inspection applications.</sub>
</p>
