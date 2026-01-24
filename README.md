# MULTI-LEVEL SECURITY ACCESS SYSTEM

## AIM

The objective of this project is to provide high-level security by implementing a three-tier authentication system that ensures access is granted only to authorized users.

The authentication levels include:
1. RFID Card Verification  
2. Password Verification using Keypad  
3. Fingerprint Verification using R305 Module  

Access is granted only when all three authentication levels are successfully verified.

---

## BLOCK DIAGRAM

![Block Diagram](https://github.com/user-attachments/assets/cdb1bb2a-a1a0-4b14-b382-4f3698a6d0a9)

---

## REQUIREMENTS

### Hardware Requirements
- LPC2148 Microcontroller  
- RFID Reader and RFID Cards  
- R305 Fingerprint Module  
- 16x2 LCD Display  
- AT24C256 EEPROM  
- 4x4 Matrix Keypad  
- L293D Motor Driver  
- DC Motor  
- Switch  
- USB-to-UART Converter  

### Software Requirements
- Embedded C  
- KEIL µVision IDE  
- Flash Magic  

---

## PROJECT DEVELOPMENT STEPS

### 1. Project Structure Setup
The following driver files are included:
- lcd.c / lcd.h  
- uart.c / uart.h  
- delay.c / delay.h  
- keypad.c / keypad.h  
- i2c.c / i2c.h  

---

### 2. Individual Module Testing

#### LCD Module
- Display characters, strings, and integers.

#### Keypad Module
- Detect key presses and display corresponding values on LCD.

#### EEPROM Module
- Write N bytes of data.
- Read and display stored data on LCD.

#### UART Module
- Transmit and receive data using interrupt-based UART.
- Verified using PC terminal.

---

### 3. RFID Module Testing

The RFID reader sends card data through UART at 9600 baud rate.

Example output for card number `12345678`:
0x02 31 32 33 34 35 36 37 38 0x03

### 4. Password Verification (Keypad)

- Password is entered using the keypad.
- Entered password is compared with EEPROM-stored password.

LCD Display:
Enter Password
Access Granted


If the password is incorrect or a timeout occurs, the system resets.

---

### 5. Fingerprint Authentication (R305 Module)

Fingerprint verification process:
1. Capture fingerprint image
2. Convert image to character file
3. Search template in fingerprint module memory

LCD Display:

Place Finger
Scanning...
Securely Verified


---

## PROJECT IMAGES

### KEIL µVision Project Screenshot
![KEIL Project](https://github.com/user-attachments/assets/83f8655f-89d3-44df-b2ef-e9c2016ae3c4)

### Hardware Setup
![Hardware Setup](https://github.com/user-attachments/assets/31a0d5a1-aa0e-4b53-b624-99d471e73783)

---

## 🎥 Project Demo Video
[▶ Watch Multi-Level Security Access System Demo](https://drive.google.com/file/d/1JEIUoPGYE6xLdZYNYpWwYZJmNFakQJaf/view?t=7)

## ADVANTAGES
- High security using three-level authentication
- Low-cost and easily available components
- Accurate biometric verification
- EEPROM provides permanent credential storage

---

## DRAWBACKS
- Failure of any single module blocks system access
- Fingerprint module performance depends on finger condition
- RFID cards may be lost or stolen
- Increased hardware complexity

---

## CONCLUSION

This project successfully demonstrates a robust multi-level security access system using RFID, password, and fingerprint authentication. It is suitable for applications such as secure lockers, laboratories, offices, and industrial environments.

---

## AUTHOR

Harshini Sabbani  
B.Tech – Aspiring Embedded Systems Developer,ECE Graduate







