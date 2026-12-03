Project Abstract
Project Title
IoT-Based Real-Time Air Quality Monitoring and Environmental Analysis System Using ESP32
Abstract
The IoT-Based Real-Time Air Quality Monitoring and Environmental Analysis System is an educational prototype designed to collect and display selected indoor environmental readings. The system uses an ESP32 microcontroller connected to an MQ135 gas sensor module and a DHT11 temperature and humidity sensor. The ESP32 collects sensor readings and transmits them over Wi-Fi to a backend application. The backend, developed using Node.js and Express.js, is intended to store timestamped readings in MongoDB. A web dashboard developed using React.js presents the latest readings and can provide historical charts and configurable warnings.

The main objective is to make environmental readings easier to observe through an affordable connected prototype. The project combines embedded programming, sensor interfacing, wireless communication, backend API development, database management, and frontend visualization.

The MQ135 provides a broad-response sensor signal and its raw output must not be treated as an official Air Quality Index (AQI) or as an accurate concentration of a specific gas. Calibration and validation are required before attempting quantitative gas estimates. Therefore, the prototype is intended for learning and indicative monitoring, not as a replacement for certified air-quality measurement equipment.
Problem Statement
Indoor environmental conditions can change over time, while users may not have a simple way to observe sensor readings and their trends. This project proposes a connected prototype that collects selected readings and makes them accessible through a web dashboard.
Objectives
1. Build an ESP32-based sensor monitoring prototype.
2. Read the MQ135 sensor output and DHT11 temperature/humidity values.
3. Transmit readings over Wi-Fi to a backend API.
4. Store readings with timestamps in MongoDB.
5. Display current and historical readings through a React dashboard.
6. Provide configurable warnings when readings cross defined project thresholds.
Proposed Solution
The sensors connect to the ESP32. The ESP32 samples the sensors and sends a structured data payload to a Node.js/Express API over Wi-Fi. The API validates the payload and stores it in MongoDB. The React frontend requests readings from the API and displays them as dashboard cards and charts.
Expected Outcome
A working prototype that demonstrates sensor interfacing, wireless data transfer, data storage, and web-based visualization. Actual performance and accuracy must be evaluated through testing and calibration.
