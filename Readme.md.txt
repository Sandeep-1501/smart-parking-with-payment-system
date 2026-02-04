# Smart Parking System using NodeMCU (Arduino)

This project implements a Smart Parking System using NodeMCU (ESP8266) and Arduino programming.
It helps detect parking slot availability and displays the status in real time.

## Objective
To reduce traffic congestion and save time by automatically detecting available parking slots.

## Components Used
- NodeMCU (ESP8266)
- IR Sensors / Ultrasonic Sensors
- LEDs
- Jumper Wires
- Breadboard
- Power Supply

## Software Used
- Arduino IDE
- Embedded C / Arduino Programming
- (Optional) Blynk / Web Server / IoT Platform

## Working Principle
Each parking slot is monitored using sensors.
When a vehicle occupies a slot, the sensor detects it and updates the status.
The NodeMCU processes this data and displays parking availability using LEDs or an IoT dashboard.

## Applications
- Shopping malls
- Offices
- Smart cities
- Airports

## Future Scope
- Mobile app integration
- Cloud database support
- License plate recognition
- Payment automation

## Payment-Based Gate Control

The system includes a payment-based access mechanism.
The parking gate opens only after successful payment confirmation.

## Working Logic
1. Vehicle is detected at the entrance gate.
2. System checks parking slot availability.
3. User completes parking payment using an IoT dashboard or mobile application.
4. If payment status is confirmed:
   - Gate motor opens automatically.
5. If payment is not completed:
   - Gate remains closed and access is denied.

This improves security and ensures controlled parking access.

## Source Code Structure

- `arduino/arduino_slot_controller.ino`  
  Handles parking slot detection using sensors.

- `nodemcu/nodemcu_payment_gate.ino`  
  Handles payment verification, Wi-Fi communication, and gate control.

## Author
- Sandeep Singh

