# PressureTemp-Monitor
small weatherstation showing Temperature an pressure
#include <Wire.h>
#include <U8g2lib.h>
#include <Adafruit_BMP085.h>

#define I2C_SDA 8
#define I2C_SCL 10

U8G2_SSD1306_64X48_ER_F_HW_I2C u8g2(U8G2_R0, U8X8_PIN_NONE, I2C_SCL, I2C_SDA);
Adafruit_BMP085 bmp;

struct Wetterdaten {
  float temperatur;
  float druck;
  bool gueltig;
};

Wetterdaten daten = {0, 0, false};

const unsigned long UPDATE_INTERVALL = 2000;
unsigned long letzteAktualisierung = 0;

void sensorLesen() {
  float t = bmp.readTemperature();
  float p = bmp.readPressure() / 100.0F;

  if (isnan(t) || isnan(p) || p < 300.0 || p > 1100.0) {
    daten.gueltig = false;
    return;
  }

  daten.temperatur = t;
  daten.druck = p;
  daten.gueltig = true;
}

void anzeigeAktualisieren() {
  char puffer[16];

  u8g2.clearBuffer();

  if (!daten.gueltig) {
    u8g2.setFont(u8g2_font_6x10_tf);
    u8g2.drawStr(0, 22, "Sensor-");
    u8g2.drawStr(0, 34, "fehler");
    u8g2.sendBuffer();
    return;
  }

  u8g2.setFont(u8g2_font_5x7_tf);
  u8g2.drawStr(0, 7, "Temp:");

  snprintf(puffer, sizeof(puffer), "%.1f", daten.temperatur);
  u8g2.setFont(u8g2_font_10x20_tf);
  u8g2.drawStr(0, 27, puffer);
  int x = u8g2.getStrWidth(puffer);

  u8g2.drawCircle(x + 5, 15, 2);
  u8g2.drawStr(x + 9, 27, "C");

  u8g2.setFont(u8g2_font_5x7_tf);
  u8g2.drawStr(0, 36, "Druck:");

  snprintf(puffer, sizeof(puffer), "%.1f hPa", daten.druck);
  u8g2.setFont(u8g2_font_6x10_tf);
  u8g2.drawStr(0, 47, puffer);

  u8g2.sendBuffer();
}

void setup() {
  Serial.begin(115200);
  delay(500);

  Wire.begin(I2C_SDA, I2C_SCL);
  u8g2.begin();

  u8g2.clearBuffer();
  u8g2.setFont(u8g2_font_6x10_tf);
  u8g2.drawStr(0, 20, "Wetter-");
  u8g2.drawStr(0, 32, "station");
  u8g2.sendBuffer();
  delay(1500);

  if (!bmp.begin(0x77, &Wire)) {
    Serial.println("BMP180 nicht gefunden! Verkabelung pruefen.");
    u8g2.clearBuffer();
    u8g2.setFont(u8g2_font_6x10_tf);
    u8g2.drawStr(0, 14, "BMP180");
    u8g2.drawStr(0, 26, "nicht");
    u8g2.drawStr(0, 38, "gefunden!");
    u8g2.sendBuffer();
    while (true) { delay(1000); }
  }

  Serial.println("Wetterstation funktioniert");
}

void loop() {
  if (millis() - letzteAktualisierung >= UPDATE_INTERVALL) {
    letzteAktualisierung = millis();

    sensorLesen();
    anzeigeAktualisieren();

    if (daten.gueltig) {
      Serial.printf("Temp: %.1f C | Druck: %.1f hPa\n",
                    daten.temperatur, daten.druck);
    } else {
      Serial.println("Sensorwerte ungueltig");
    }
  }
}
