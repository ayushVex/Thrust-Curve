# Thrust-Curve

#include <HX711.h>

#define DOUT  26  // DT pin
#define CLK   27  // SCK pin
#define CALIBRATION_FACTOR 5775.0  // From your calibration (adjust as needed)
#define SAMPLE_INTERVAL 10  // 100Hz (10ms interval)

HX711 scale;
unsigned long last_time = 0;

void setup() {
  Serial.begin(115200);
  scale.begin(DOUT, CLK);
  delay(1000);  // Wait for HX711 to stabilize
  scale.set_scale(CALIBRATION_FACTOR);
  scale.tare();  // Zero the scale
  Serial.println("Time (s),Thrust (N)");  // Header (optional, ignored by Plotter)
}

void loop() {
  if (millis() - last_time >= SAMPLE_INTERVAL && scale.is_ready()) {
    last_time = millis();
    float thrust_kg = scale.get_units();  // Weight in kg
    float thrust_N = thrust_kg * 9.81;    // Convert to Newtons
    if (thrust_N < 0) thrust_N = 0;       // Remove negative values
    Serial.print(last_time / 1000.0);     // Time in seconds
    Serial.print(",");
    Serial.println(thrust_N);             // Thrust in Newtons
  }
}
