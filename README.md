# COMPARATIVE-ANALYSIS-OF-CHICKEN-AND-MUTTON-SPOILAGE-BY-ANALYZING-METHANE-AND-AMONIAUSING-IOT
### 📌 Project Overview:
        This project focuses on detecting spoilage in chicken and mutton by monitoring methane and ammonia gas levels using IoT technology. It uses MQ-series gas sensors to collect real-time data and applies machine learning algorithms to classify the freshness of meat. The system helps in maintaining food quality, preventing health risks, and reducing food wastage.

### 🎯 Objectives:
        Detect spoilage in chicken and mutton using gas emission patterns.
        Monitor methane and ammonia concentration in real time.
        Compare spoilage behavior between chicken and mutton.
        Apply machine learning for spoilage classification.
        Improve food safety awareness using automation.

### 🛠️ Technologies & Components Used:
        - **Hardware:**
                Arduino / ESP Board
                MQ-4 Gas Sensor (Methane Detection)
                MQ-135 Gas Sensor (Ammonia and Air Quality)
                IR Temperature Sensor
                Connecting Wires & Breadboard
                Power Supply
        
        - **Software:**
                Arduino IDE
                Python
                Machine Learning (CNN / Classification Model)
                Serial Communication
                Jupyter Notebook / Colab
                GitHub

### ⚙️ Working Principle:
        Gas sensors collect methane and ammonia levels from meat samples.
        Sensor values are read using Arduino.
        Data is sent via serial communication to a computer or cloud.
        Environmental data (temperature and gas concentration) is processed.
        A machine learning model classifies spoilage into:
                      Fresh
                      Moderate spoilage
                      High spoilage
        Results are displayed and logged for analysis.

### 📊 Machine Learning Approach:
        Dataset collected from real-time sensor readings.
        Pre-processing and normalization of sensor value.
        Feature extraction based on gas concentration.
        Trained classification model to predict spoilage level.
        Evaluated accuracy and performance using test data.

### 🧪 Results & Observations:
        Chicken spoils faster than mutton.
        Ammonia levels rise sharply during advanced spoilage.
        Methane presence indicates microbial activity.
        Combined sensor analysis improves prediction accuracy.
        The model successfully differentiates spoilage stages.
        
