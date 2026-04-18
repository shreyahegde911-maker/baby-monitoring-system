# Baby Room Temperature Monitoring System

## Course
**MPCA (Microprocessor and Computer Architecture)**

## Domain
**Health and Safety**

## Project Title
**Baby Room Temperature Monitor with Alert**

## Project Objective

To design and implement a microcontroller-based system that continuously monitors room temperature and humidity, and triggers a buzzer and LED alert when the temperature exceeds a safe threshold for a baby's environment.

## System Description

This project ensures a safe environment for babies by monitoring temperature and humidity in real time.
When the temperature exceeds a predefined safe limit, the system automatically activates alerts such as a buzzer and LED indicator.

Additionally, an IR sensor is used to detect presence, ensuring the system operates only when someone is in the room.

## Components Used

* **Arduino Uno**
  Main controller that executes the program and controls all components

* **DHT11 Sensor**
  Measures temperature and humidity continuously

* **IR Sensor**
  Detects presence and activates the system accordingly

* **Buzzer**
  Produces sound alert when temperature exceeds threshold

* **LED Indicator**
  Red LED glows when temperature crosses safe limit

* **16x2 LCD Display**
  Displays real-time temperature and humidity values

## Working Principle
1. The DHT11 sensor continuously reads temperature and humidity
2. The IR sensor checks for presence in the room
3. Data is displayed on the LCD screen in real time
4. If temperature exceeds the set threshold:
   * Buzzer is activated
   * Red LED turns ON
5. If temperature is normal:
   * System remains in monitoring mode

## Features
* Real-time monitoring
* Automatic alert system
* Presence-based activation
* Cost-effective implementation
* Easy to use and maintain

## Limitations
* Limited accuracy of DHT11 sensor
* Depends on continuous power supply
* No remote monitoring (can be added in future)

## Future Enhancements
* Mobile app integration for remote monitoring
* WiFi module (IoT-based system)
* Camera integration for live monitoring
* More accurate sensors (DHT22, etc.)
