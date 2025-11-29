Smart Lock System (Bluetooth + Fingerprint)

This project is a secure Smart Lock System built using Arduino Nano, Relay Module, Bluetooth Module, and Fingerprint Lock App.
The lock can be controlled wirelessly using Bluetooth and authenticated using fingerprint recognition inside the Android application.

📌 Features

🔒 Fingerprint Authentication

📱 Bluetooth-based lock/unlock

⚡ Relay-based physical lock control

🔌 Works with 12V electronic lock

🧩 User-friendly Android application

🔐 Multi-device ON/OFF control interface

🛠 Components Used

Arduino Nano

HC-05 Bluetooth Module

1-Channel Relay Module

12V Electronic Door Lock

12V DC Adapter

Jumper Wires

Android App (Fingerprint + Bluetooth UI)

📱 App Interface (Screenshots)
🔵 Main Screen

Shows Device ON/OFF switches

Button to Connect Bluetooth Device

🖐 Fingerprint Authentication

“Scan your finger” popup

Successful scan shows Fingerprint recognized

(These screenshots can be added in /screenshots/ folder.)

📁 Files Included

smart_lock.ino — Arduino Code

circuit_diagram.png — Circuit Diagram

components.txt — List of components

/screenshots/ — App UI images

README.md — Project documentation

🔌 Circuit Connections
Component	Arduino Nano Pin
HC-05 Bluetooth Tx	Rx (D0)
HC-05 Bluetooth Rx	Tx (D1)
Relay IN	D7
Lock +	12V Adapter +
Lock –	Relay NO/COM

⚠ Note: HC-05 module should be connected with 3.3V logic divider if needed.

🚀 How to Run the Project

Connect all components as per the circuit diagram

Open smart_lock.ino in Arduino IDE

Select Arduino Nano and the correct COM port

Upload the code

Open the mobile app → Tap Connect Bluetooth Device

Choose HC-05 (default password: 1234 or 0000)

Tap Lock → App asks for fingerprint

On valid fingerprint → Relay activates → Door unlocks
