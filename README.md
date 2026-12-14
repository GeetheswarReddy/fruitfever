
# 🍎 FreshScan — IoT Fruit Freshness & Shelf-Life Prediction

FreshScan is a hybrid edge-cloud IoT system that combines computer vision, environmental sensing and machine learning to estimate fruit ripeness and remaining shelf life.

The system distributes computation across two ESP32 microcontrollers and a cloud-hosted Flask API, balancing hardware constraints, computational efficiency and network usage.

## Features

- Fruit identification: Apple, Banana and Orange.
- Ripeness classification: Unripe, Ripe and Rotten.
- Continuous shelf-life estimation using linear regression.
- On-device temperature, humidity and gas sensing.
- Real-time monitoring through Blynk IoT.
- LCD display and automated spoilage alerts.
- Scheduled and on-demand camera scans.

## System Architecture

```text
             Physical Fruit
              /          \
             /            \
      ESP32-CAM       DHT11 + MQ-2
          |                 |
     JPEG Image             |
          |                 |
     Flask ML API           |
     CNN Classifier         |
          |                 |
   Fruit + Ripeness         |
          |                 |
      UART @ 9600           |
          |                 |
          v                 v
        ESP32 Dev Board (Main Controller)
                      |
            Local Linear Regression
                      |
           Estimated Shelf Life (Days)
                      |
         LCD / Buzzer / Blynk Dashboard
```

## How It Works

1. The ESP32 Dev Board collects temperature, humidity and gas sensor readings.
2. The ESP32-CAM captures an image of the fruit.
3. The image is transmitted to a cloud-hosted Flask REST API.
4. A CNN classifies the fruit type and ripeness.
5. The classification result is transmitted to the Dev Board through UART.
6. The Dev Board combines environmental readings and classification features to estimate remaining shelf life using a previously trained linear regression equation.
7. If the fruit is classified as rotten, regression is bypassed and the remaining shelf life is set to zero.
8. Results are displayed on the LCD and Blynk dashboard, with alerts for approaching spoilage.

## Machine Learning

### Image Classification

The CNN classifies images into nine categories, representing three ripeness stages across three fruit types.

- Framework: TensorFlow / Keras
- Dataset source: Kaggle
- Image preprocessing: RGB conversion, resizing to 64×64 and normalization
- Output: Fruit type, ripeness and confidence
- Reported classification accuracy: Approximately 89%, based on recalled project evaluation. Original evaluation artifacts are not currently available.

### Shelf-Life Regression

A linear regression model was trained in Python during development. Its learned equation was transferred to the ESP32 Dev Board for lightweight local inference.

The model combines environmental sensor readings with encoded classification features to predict a continuous shelf-life value in days.

This approach avoids running a full machine learning framework on the microcontroller and reduces dependence on cloud computation for regression.

The original regression evaluation metric and trained coefficients are not included in the published repository.

## Hardware

| Component | Purpose |
|---|---|
| ESP32 Dev Board | Main controller and local regression |
| ESP32-CAM | Image capture and cloud API communication |
| DHT11 | Temperature and humidity measurement |
| MQ-2 | Nonspecific gas sensing |
| 16×2 I2C LCD | Local display |
| Active buzzer | Spoilage alerts |
| CH340 USB-TTL | ESP32-CAM programming |

See [Hardware Connection Diagram](hardware/connection_diagram.svg).

## Engineering Challenges

### GPIO Contention

Using a single ESP32 for camera operations, environmental sensing and peripheral control created hardware integration challenges.

We separated these responsibilities across two ESP32 boards communicating through UART.

### Camera Memory Constraints

During prototype testing, the ESP32-CAM experienced intermittent capture failures suspected to be related to framebuffer and memory constraints.

We reduced the capture resolution from QVGA (320×240) to QQVGA (160×120), reducing the pixel count by 75% and lowering memory pressure.

### Incorrect Predictions for Rotten Fruit

Environmental readings could produce misleading regression predictions even when the fruit was visibly rotten.

We introduced conditional logic to bypass regression whenever the image classifier identified rotten produce.

### Cloud Cold Starts

Hosting the Flask API on a free-tier cloud platform introduced cold-start delays. These delays were an important consideration during camera and API integration.

## Prototype Testing

The integrated prototype was tested over one week using:

- 3 apples
- 3 bananas
- 3 oranges
- 1 additional sample for edge-case testing

Testing focused on image classification, environmental sensing, shelf-life estimation and hardware-software integration.

This was a small-scale functional experiment rather than a statistically comprehensive validation study.

## Technology Stack

| Layer | Technologies |
|---|---|
| Embedded firmware | C++, Arduino-ESP32 |
| Communication | UART, HTTP, HTTPS, MQTT |
| Backend | Python, Flask, REST API |
| Machine learning | TensorFlow, Keras, scikit-learn |
| Cloud | Render |
| IoT Dashboard | Blynk IoT |
| Version control | Git, GitHub |

## Design Decisions

- Dual ESP32 architecture to separate camera and sensor workloads.
- Cloud-based image classification to avoid computationally expensive CNN inference on constrained hardware.
- Edge-based linear regression for lightweight numerical computation.
- UART for simple, low-overhead communication between microcontrollers.
- Blynk for rapid IoT dashboard development.
- Classification-based regression bypass for visibly rotten produce.

## Repository Structure

```text
FreshScan/
├── firmware/
│   ├── ESP32_DevBoard/
│   └── ESP32_CAM/
├── hardware/
│   ├── connection_diagram.svg
│   └── workflow_diagram.svg
├── docs/
│   ├── WORKFLOW.md
│   ├── PROTOCOL.md
│   └── SETUP.md
├── LICENSE
└── README.md
```

## Companion API Repository

[FreshScan — Flask Machine Learning API](https://github.com/GeetheswarReddy/fresh_scan_api)

## Known Limitations

- Currently supports only three fruit types.
- The CNN does not have a dedicated unknown-object class.
- MQ-2 is not a selective or calibrated ethylene sensor.
- Cloud-based classification requires network connectivity.
- Regression requires broader real-world validation.
- Lighting and camera positioning can influence classification.
- The published firmware snapshot does not fully reflect the final prototype's on-device regression logic or QQVGA configuration.

## Future Improvements

- Larger real-world training datasets.
- Model evaluation using MAE, RMSE and R².
- Automated API and firmware testing.
- Improved UART error handling.
- Unknown-object detection.
- On-device image classification using TinyML.
- Historical sensor data storage and trend analysis.

## Contributors

- Geetheswar Reddy
- Himanshu Sastry

Both contributors jointly designed, developed, integrated, tested and debugged all major components of the system, including embedded firmware, machine learning models, backend API and IoT dashboard.

## License

MIT License


---
##Images
<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/54eb404f-c243-4172-a62c-58664d89b36b" />

## License

MIT — free to fork, learn from, and remix.
