# Gold Rate Display Standard Controller

Android application developed in Java for monitoring and managing Gold Rate digital display systems using ESP32-based IoT devices and Wi-Fi communication.

---

## Overview

Gold Rate Display Standard Controller is an Android-based display management solution designed to control and update digital gold rate display boards in real time.

The application provides an operator-friendly interface for managing gold rate information, updating display values, controlling scrolling messages, monitoring ESP32 connectivity, and synchronizing information with the connected LED display system.

The system is suitable for jewellery stores, gold trading businesses, bullion displays, financial information boards, and other digital gold rate display applications.

---

## Features

### Real-Time Gold Rate Management

* Real-time gold rate updates
* Display value management
* Instant content synchronization
* Dynamic display refresh

### Gold Rate Information Management

* Gold rate display management
* Multiple rate/value field support
* Quick modification of rate values
* Real-time information transmission

### Scrolling Text Management

* Dynamic scrolling text support
* Real-time scrolling message updates
* Promotional message display
* Customer information announcements

### ESP32 Device Communication

* ESP32-based display controller integration
* Wi-Fi-based device communication
* Device connectivity monitoring
* Real-time data transmission

### Display Status Monitoring

* ESP32 connection status
* Wi-Fi connectivity monitoring
* Display communication status
* Connection verification

### Dashboard Interface

* User-friendly Android interface
* Gold rate management controls
* Display configuration options
* Real-time status information

### Local Configuration Storage

* SharedPreferences integration
* Persistent application settings
* Automatic configuration restoration
* Local display data storage

---

## Technology Stack

### Frontend

* Android XML Layouts
* Material Design Components

### Backend Logic

* Java

### Communication

* Wi-Fi
* HTTP Communication
* ESP32

### Local Storage

* SharedPreferences

### IoT Device

* ESP32-based Gold Rate Display Controller

---

## Architecture

```text
Android Application
        │
        │ Wi-Fi / HTTP
        ▼
ESP32 Display Controller
        │
        │ Display Data
        ▼
Gold Rate
Digital LED Display
```

---

## Project Structure

```text
app/
├── src/main/java
│   ├── MainActivity.java
│   ├── SettingsActivity.java
│   ├── GoldRateData.java
│   ├── NetworkManager.java
│   └── Utility Classes
│
├── src/main/res
│   ├── layout
│   ├── drawable
│   ├── anim
│   ├── values
│   └── mipmap
│
├── AndroidManifest.xml
└── build.gradle.kts
```

---

## Requirements

* Android Studio
* Android SDK 24+
* Java 8+
* ESP32 Device
* Gold Rate Digital Display Board
* Wi-Fi Network
* Android Device or Emulator

---

## Installation

### Clone Repository

```bash
git clone git@github.com:vishalbaluri/Gold-Rate-Display-Standard-Controller.git
```

### Open Project

1. Open the project in Android Studio.
2. Select **Open Existing Project**.
3. Select the cloned project directory.
4. Allow Gradle synchronization to complete.

### Configure Device

1. Power on the ESP32 display controller.
2. Connect the Android device to the required Wi-Fi network.
3. Ensure the Android application and ESP32 controller can communicate with each other.

### Build Project

```bash
./gradlew build
```

### Run Application

1. Connect an Android device or start an emulator.
2. Build the application.
3. Launch the application.
4. Verify communication with the ESP32 display controller.

---

## Usage

### Step 1

Launch the application.

### Step 2

Connect the Android device to the required Wi-Fi network.

### Step 3

Verify the ESP32 display controller connection.

### Step 4

Enter or update the required gold rate information.

### Step 5

Configure additional display values or scrolling messages if required.

### Step 6

Send the updated information to the display controller.

### Step 7

Verify the updated gold rate on the connected digital display.

### Step 8

Modify and resend the information whenever the gold rate changes.

---

## Permissions Used

* INTERNET
* ACCESS_NETWORK_STATE
* ACCESS_WIFI_STATE

---

## Key Functionalities

* Gold rate display management
* Real-time gold rate updates
* Display value management
* Scrolling text management
* ESP32 integration
* Wi-Fi communication
* Device connectivity monitoring
* Local configuration persistence

---

## Use Cases

* Jewellery Store Gold Rate Displays
* Gold Rate Boards
* Jewellery Shop Digital Displays
* Bullion Rate Displays
* Gold Trading Information Boards
* Customer Information Displays
* Digital LED Signage

---

## Future Enhancements

* Automatic gold rate updates
* Cloud-based rate synchronization
* Multiple display controller support
* Remote display monitoring
* Scheduled display updates
* Historical gold rate tracking
* Display health monitoring
* Update and activity logs

---

## Security Notes

* Never commit passwords or private credentials.
* Do not expose production device credentials in source code.
* Secure ESP32 communication in production environments.
* Restrict access to display control functionality.
* Use appropriate network security configurations.

---

## Author

Developed for Gold Rate Digital Display Management System.
