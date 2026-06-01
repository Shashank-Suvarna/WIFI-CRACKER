# WIFI-CRACKER
DESCRPITION
This project is a Python script designed to scan available Wi-Fi networks and attempt to crack the password of a selected network using a brute-force approach. The script uses the pywifi library to handle Wi-Fi connections and automates password attempts using multithreading.


Features
Scans for available Wi-Fi networks and displays their signal strength.
Allows the user to select a target network.
Generates and tests passwords using a predefined character set.
Uses multithreading to optimize speed.
Supports WPA3 encryption.


Requirements
Python 3.6+
pywifi library
Administrator privileges to manage network profiles


Installation
Install Python if not already installed.
Install the required dependencies using pip:
pip install pywifi
Run the script with administrator privileges:
python script.py


Usage
The script will scan for available Wi-Fi networks.
Select a network by entering its corresponding number.
The script will generate and attempt passwords until the correct one is found.
If a valid password is discovered, it will be displayed on the screen.


Disclaimer
This tool is intended for educational and security testing purposes only. Unauthorized access to Wi-Fi networks is illegal and unethical. Use this script only on networks you own or have explicit permission to test.
