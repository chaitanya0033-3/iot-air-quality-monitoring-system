The architecture separates sensing, data transfer, storage, and visualization.

Data Flow
1. The MQ135 module provides a gas-sensor signal and the DHT11 provides temperature and relative humidity.
2. The ESP32 reads the sensors and prepares a timestamped data payload.
3. The ESP32 sends the payload over Wi-Fi to the Node.js/Express backend.
4. The backend validates and stores the reading in MongoDB.
5. The React dashboard requests current or historical readings from the backend and displays them.
Example Payload
{
  "deviceId": "esp32-room-01",
  "mq135Raw": 1234,
  "temperatureC": 27.4,
  "humidityPercent": 61.2,
  "recordedAt": "2026-12-03T08:00:00.000Z"
}
These values are illustrative examples only, not measured project results.
