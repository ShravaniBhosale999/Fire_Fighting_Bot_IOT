# Fire_Fighting_Bot_IOT
# IoT Based Fire Fighting Robot 🚒

## Project Description
This project presents an IoT-based fire fighting robot designed to detect and suppress fire automatically. The system uses multiple flame sensors to detect fire and an ESP32 microcontroller to control the robot's movement and fire extinguishing mechanism. When fire is detected, the robot moves toward the source and activates a water pump to extinguish it. A mobile notification is also sent through the Pushbullet application.

## Problem Statement
- Delayed human response increases fire damage.
- Firefighters face life-threatening risks in hazardous environments.
- There is a need for an autonomous fire detection and suppression system.

## Components Used
- ESP32 Microcontroller
- IR Flame Sensors (Left, Centre, Right)
- Servo Motors for robot movement
- Relay Module
- Water Pump
- Water Tank
- Power Supply
- Pushbullet Mobile Notification System

## Methodology
1. Flame sensors continuously monitor the surroundings for fire.
2. When fire is detected, the signal is sent to the ESP32 controller.
3. Based on the sensor input, the robot moves toward the fire source using servo motors.
4. The relay module activates the water pump.
5. Water is sprayed from the tank to extinguish the fire.
6. A notification is sent to the user's mobile device through the Pushbullet app.

## Applications
- Smart homes and buildings
- Hazardous industrial environments
- Metro stations
- Warehouses and storage facilities

## Project Status
⚠️ Work in Progress  
The hardware integration and testing phase is currently ongoing.

## Author
Shravani Bhosale
