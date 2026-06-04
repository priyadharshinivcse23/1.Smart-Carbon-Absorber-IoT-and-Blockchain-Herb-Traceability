# Smart Carbon Absorber Using IoT

## Description
An IoT-based environmental monitoring system designed to detect and reduce harmful carbon emissions.

## Features
- Real-time carbon monitoring
- Environmental analysis
- IoT-based sensing system

## Technologies Used
- IoT
- Sensors
- Arduino
- Embedded Systems

## code
#define BLYNK_TEMPLATE_NAME "Smart carbon absover"
#define BLYNK_TEMPLATE_ID "TMPL3ujMlnlb6"
#define BLYNK_AUTH_TOKEN "H9gB4ipjgX26NxGovhgO7q4bz6FDBh1B"

#define BLYNK_PRINT Serial
#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>

char ssid[] ="project";
char pass[] ="123456789";

String inputString = "";

int temperature = 0;
int co2 = 0;
int motor = 0;

void setup()
{
  Serial.begin(9600);   // UART from Arduino
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
  
}

void loop()
{
  Blynk.run();

  while (Serial.available())
  {
    char c = Serial.read();

    if (c == '>')
    {
      parseData(inputString);
      inputString = "";
    }
    else if (c != '<')
    {
      inputString += c;
    }
  }
}

void parseData(String data)
{
  int tIndex = data.indexOf("T:");
  int cIndex = data.indexOf("C:");
  int mIndex = data.indexOf("M:");

  if (tIndex >= 0 && cIndex >= 0 && mIndex >= 0)
  {
    temperature = data.substring(tIndex + 2, data.indexOf(",", tIndex)).toInt();
    co2 = data.substring(cIndex + 2, data.indexOf(",", cIndex)).toInt();
    motor = data.substring(mIndex + 2).toInt();

    Serial.print("Temp: ");
    Serial.println(temperature);

    Serial.print("CO2: ");
    Serial.println(co2);

    Serial.print("Motor: ");
    Serial.println(motor);

    Blynk.virtualWrite(V0, temperature);
    Blynk.virtualWrite(V1, co2);
    Blynk.virtualWrite(V2, motor);
  }
}

## Team
V Priyadharshini
E karishma
 monisha
bharani 

