# SOIL-MOISTURE-SENSOR
Soil moisture monitoring is the "eyes" of the system, using a capacitive sensor to measure water content. Unlike resistive types, it resists corrosion by treating soil as a dielectric to change capacitance. The ESP32 reads this as analog voltage via ADC, mapping it to a 0–100% scale to trigger irrigation only when needed.
