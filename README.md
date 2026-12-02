
<p align="center">
  <img src="logo.png" alt="PLC–Raspberry Pi OCR Inspection System Logo" width="150">
</p>

<h1 align="center">PLC–Raspberry Pi OCR Inspection System</h1>

<h3 align="center">
  A Raspberry Pi-based inspection interface integrating camera vision,
  OCR text verification, and PLC communication.
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-Embedded%20System-C51A4A?logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/PLC-Modbus%20TCP-orange" alt="PLC Modbus TCP">
  <img src="https://img.shields.io/badge/Computer%20Vision-OpenCV-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/OCR-Tesseract-blue" alt="Tesseract OCR">
  <img src="https://img.shields.io/badge/GUI-Tkinter%20%7C%20ttkbootstrap-7952B3" alt="Tkinter">
</p>


This project is a Raspberry Pi-based industrial inspection application designed to work alongside a Programmable Logic Controller (PLC).

The Raspberry Pi runs a graphical interface that displays a live camera feed, performs Optical Character Recognition (OCR), and verifies whether the text detected on a product matches a predefined reference.

The PLC and Raspberry Pi communicate through Modbus TCP. The PLC can send a product reference and trigger an inspection. The Raspberry Pi processes the image, determines the inspection result and sends an OK/NOK status back to the PLC.

The application is designed for use in an industrial inspection environment, where a visual interface and communication with the automation controller are both required.
The system is organized around three main components:
- PLC: Controls the automation process, selects the inspection reference and triggers the inspection.
- Raspberry Pi: Processes camera images, performs OCR and communicates with the PLC.
- Camera: Captures images of the product or printed information for inspection.
```
flowchart TD
    A[PLC] -->|Modbus TCP: Reference and Start Command| B[Raspberry Pi]
    B --> C[Python GUI]
    C --> D[Camera - OpenCV]
    D --> E[Region of Interest]
    E --> F[Tesseract OCR]
    F --> G[Text Comparison]
    G --> H{Inspection Result}
    H -->|Match| I[OK]
    H -->|No Match| J[NOK]
    I --> K[Send Result to PLC]
    J --> K
    K --> A
```
- Real-time camera feed using OpenCV.
- Camera processing in a background thread.
- Support for a USB webcam or a compatible camera device.
- Responsive display adapted to different screen sizes, including an 800 × 480 display.
- Text extraction using Tesseract OCR.
- Selection of a Region of Interest (ROI) directly on the camera image.
- Comparison between detected text and the expected reference.
- Text normalization to handle common OCR character confusions.
- Automatic inspection result: OK or NOK.
- Add, edit and remove inspection references.
- Define an expected text for each reference.
- Configure the inspection region for each reference.
- Store reference information in references.json.
- Maintain OK and NOK inspection counters.
- Modbus TCP communication between the Raspberry Pi and PLC.
- Receive inspection references from the PLC.
- Receive a start-inspection command.
- Send inspection results back to the PLC.
- Display PLC connection status.
- Enable or disable Modbus communication through the interface.
- Built with Tkinter and ttkbootstrap.
- Dynamic theme selection.
- Full-screen interface for industrial displays.
- Virtual keyboard for touchscreen interaction.
- Separate windows for reference management and settings.
Technology	Purpose
Python	Main application development
Raspberry Pi	Embedded processing platform
Tkinter	Graphical user interface
ttkbootstrap	GUI themes and styling
OpenCV	Camera acquisition and image processing
Tesseract OCR	Text recognition
Pytesseract	Python interface for Tesseract
Pillow	Image display and conversion
NumPy	Image-processing support
PyModbus	Modbus TCP communication
JSON	Reference configuration and storage
- Raspberry Pi (compatible with the required Python dependencies).
- Camera module or USB webcam.
- PLC supporting Modbus TCP communication.
- Ethernet or another suitable network connection between the PLC and Raspberry Pi.
- Display, preferably a touchscreen for direct interaction.
- Raspberry Pi OS or another compatible Linux system.
- Python 3.
- Tesseract OCR engine.
- Python dependencies listed in requirements.txt.
```
git clone https://github.com/hadil-ftini/Gui_Ocr.git
cd Gui_Ocr
```
On Raspberry Pi OS:
```
sudo apt update
sudo apt install tesseract-ocr
```
It is recommended to use a virtual environment:
```
python3 -m venv .venv
source .venv/bin/activate
```
Install the project dependencies:
```
pip install -r requirements.txt
```
The current main.py initializes the Modbus manager with:
```
self.modbus_manager = mm.ModbusManager(
    host="127.0.0.1",
    port=5502
)
```
Change the host to the PLC's IP address and configure the port according to your PLC Modbus TCP server.

For example:
```
self.modbus_manager = mm.ModbusManager(
    host="192.168.1.10",
    port=502
)
```
The IP address and port above are examples. Use the actual network configuration of your PLC.
```
python main.py
```
1. Start the application on the Raspberry Pi.
2. Check the camera feed and PLC connection status.
3. Open the reference management interface.
4. Add a reference by entering its name and expected text.
5. Select the corresponding Region of Interest (ROI) on the live camera preview.
6. Save the reference.
7. Select the reference manually or allow the PLC to provide it.
8. Start the OCR inspection manually or through the PLC start command.
9. The application displays the inspection result:
   - OK: The detected text matches the expected text.
   - NOK: The detected text does not match the expected text.
10. The inspection result is sent to the PLC through Modbus TCP.
```
Gui_Ocr/
│
├── main.py                 # Main GUI and application logic
├── camera_module.py        # Camera acquisition and OCR processing
├── theme_module.py         # GUI theme management
├── modbus_manager.py       # PLC communication module (required)
├── requirements.txt        # Python dependencies
├── references.json         # Saved inspection references and counters
├── logo.png                # Application logo
└── README.md               # Project documentation
```
- main.py contains the main application logic, GUI, background workers and PLC communication workflow.
- camera_module.py handles camera acquisition, ROI processing and OCR text comparison.
- theme_module.py provides the available ttkbootstrap themes.
- references.json stores inspection reference names, expected text, ROI coordinates and inspection counters.
- modbus_manager.py is required by the main application to manage Modbus communication and result codes.
Important: The current public repository file listing does not show modbus_manager.py, although main.py imports it. Add this module to the repository before expecting a fresh installation to run successfully. Its implementation must provide the ModbusManager, RESULT_OK, RESULT_NOK and RESULT_IDLE interfaces used by main.py.
- Add a dedicated PLC communication configuration screen.
- Support additional OCR languages and configurable recognition parameters.
- Improve inspection history and exportable reports.
- Add more camera configuration options.
- Improve connection recovery and communication diagnostics.
- Add deployment instructions for automatic startup on Raspberry Pi.
Hadil Ftini

Electrical Engineering Student | Embedded Systems | Robotics | IoT
- GitHub: https://github.com/hadil-ftini
- LinkedIn: https://www.linkedin.com/in/ftini-hadil/
- Portfolio: https://hadil-ftini.github.io/
<p align="center">   Developed for embedded vision and industrial automation applications. </p>
