# embed
# Smart Farm Monitoring & Automation System

## Project Overview
The Smart Farm system is an IoT-based solution designed to automate essential agricultural tasks. By utilizing real-time sensor data, the system optimizes environmental conditions for plant growth, reduces water waste, and ensures optimal lighting and temperature control without manual intervention.



## Control Logic & Functionality

| Module | Sensor | Actuator | Logic |
| :--- | :--- | :--- | :--- |
| **Lighting** | Light Intensity | LED Light | Light ON when intensity is low (night/shaded); OFF when intensity is high (daylight). |

| **Irrigation** | Soil Moisture | Water Pump | Pump ON when soil is dry (low moisture); OFF when soil is hydrated. |

| **Climate** | Thermistor | Fan | Fan ON when temperature exceeds threshold; OFF when cooled. |

## Hardware Components
* **Microcontroller:** ESP32 Development Board
* **Sensors:** * LDR (Light Dependent Resistor)
    * Soil Moisture Sensor
    * NTC Thermistor
* **Actuators:**
    * LED Light
    * Water Pump (controlled via Relay)
    * DC Fan (controlled via Relay)

## System Features
* **Modular Automation:** Independent control loops for light, water, and temperature management.
* **IoT Integration:** Data is uploaded to [ThingSpeak](https://thingspeak.com/) for real-time monitoring and historical data analysis.
* **Scalable Design:** The codebase is structured into functional modules, making it easy to add or modify individual system components.

## How It Works
1. **Light Control:** The LDR measures ambient light. If the level falls below the set threshold, the LED is triggered to provide supplemental light.
2. **Irrigation Control:** The soil moisture sensor detects the hydration level of the soil. When it detects dry conditions, the pump activates to irrigate the plant.
3. **Climate Control:** The thermistor monitors the ambient temperature. If the temperature rises above the safety threshold, the fan activates to cool the environment.
4. **Data Logging:** All sensor values and actuator states are sent to the cloud every second to track the farm's performance.

## License
This project is open-source and available for educational use.