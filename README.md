# Sensors Explained

Code and ESP32 wiring for the **Sensors Explained** Shorts by Dr. Mohamed A. Torad (Electronics and Communication Engineering, HTI) on the YouTube channel *Mohamed A. Torad* (@HTI2007).

Board: ESP32 DevKit (30-pin), Arduino IDE with the ESP32 core. Open the Serial Monitor at 115200 baud.

## Part 1: Ultrasonic Sensor HC-SR04

**Wiring:** On ESP32, power it from 5 volts, and use a voltage divider on Echo, because Echo outputs 5 volts.

```cpp
const int TRIG=5, ECHO=18;   // Echo through 1k/2k divider
void setup(){Serial.begin(115200);pinMode(TRIG,OUTPUT);pinMode(ECHO,INPUT);}
void loop(){digitalWrite(TRIG,LOW);delayMicroseconds(2);digitalWrite(TRIG,HIGH);delayMicroseconds(10);digitalWrite(TRIG,LOW);
  long us=pulseIn(ECHO,HIGH,30000); Serial.printf("Distance: %.1f cm\n", us/58.0); delay(200);}
```

## Part 2: PIR Motion Sensor HC-SR501

**Wiring:** Power it from 5 volts. The output is already 3.3 volts, so connect it straight to a GPIO.

```cpp
const int PIR=27;
void setup(){Serial.begin(115200);pinMode(PIR,INPUT);pinMode(2,OUTPUT);}
void loop(){bool m=digitalRead(PIR);digitalWrite(2,m);if(m)Serial.println("Motion!");delay(100);}
```

## Part 3: DHT11 and DHT22

**Wiring:** On ESP32, connect it to 3.3 volts, and data to GPIO 4.

```cpp
#include <DHT.h>          // "DHT sensor library" by Adafruit
DHT dht(4, DHT22);           // use DHT11 for the blue sensor
void setup(){Serial.begin(115200);dht.begin();}
void loop(){Serial.printf("T=%.1f C  H=%.1f %%\n",dht.readTemperature(),dht.readHumidity());delay(2000);}
```

## Part 4: MPU6050 Accelerometer and Gyro

**Wiring:** On ESP32, SDA goes to GPIO 21, and SCL to GPIO 22.

```cpp
#include <Wire.h>
void setup(){Serial.begin(115200);Wire.begin(21,22);Wire.beginTransmission(0x68);Wire.write(0x6B);Wire.write(0);Wire.endTransmission();}
void loop(){Wire.beginTransmission(0x68);Wire.write(0x3B);Wire.endTransmission(false);Wire.requestFrom(0x68,6);
  int16_t ax=Wire.read()<<8|Wire.read(), ay=Wire.read()<<8|Wire.read(), az=Wire.read()<<8|Wire.read();
  Serial.printf("ax=%.2fg ay=%.2fg az=%.2fg\n",ax/16384.0,ay/16384.0,az/16384.0);delay(200);}
```

## Part 5: LDR Light Sensor

**Wiring:** Power it from 3.3 volts. AO goes to GPIO 34, and DO to GPIO 25.

```cpp
void setup(){Serial.begin(115200);pinMode(25,INPUT);}
void loop(){Serial.printf("Light raw=%d  dark=%d\n",analogRead(34),digitalRead(25));delay(300);}
```

## Part 6: Soil Moisture Sensor

**Wiring:** Power it from 3.3 volts and read AOUT on GPIO 35.

```cpp
const int DRY=3000, WET=1200;   // calibrate these
void setup(){Serial.begin(115200);}
void loop(){int r=analogRead(35);Serial.printf("Moisture: %d %%\n",constrain(map(r,DRY,WET,0,100),0,100));delay(1000);}
```

## Part 7: MQ-2 Gas and Smoke Sensor

**Wiring:** AO can reach 5 volts, so use a voltage divider before the ESP32 pin.

```cpp
// AO -> 10k -> GPIO34 -> 20k -> GND. Let the heater warm up first.
void setup(){Serial.begin(115200);}
void loop(){int r=analogRead(34);Serial.printf("Gas raw=%d %s\n",r,r>1800?"ALARM":"");delay(500);}
```

## Part 8: IR Obstacle Sensor

**Wiring:** Power it from 3.3 volts. OUT goes to GPIO 26.

```cpp
void setup(){Serial.begin(115200);pinMode(26,INPUT);}
void loop(){if(digitalRead(26)==LOW)Serial.println("Obstacle!");delay(100);}   // OUT is LOW when blocked
```

## Part 9: DS18B20 Waterproof Temperature

**Wiring:** Connect data to GPIO 4, and add a 4.7 kilo ohm pull up resistor to 3.3 volts.

```cpp
#include <OneWire.h>
#include <DallasTemperature.h>
OneWire ow(4); DallasTemperature ds(&ow);   // 4.7k pull-up DQ->3V3
void setup(){Serial.begin(115200);ds.begin();}
void loop(){ds.requestTemperatures();Serial.printf("T=%.2f C\n",ds.getTempCByIndex(0));delay(1000);}
```

## Part 10: BMP280 Pressure Sensor

**Wiring:** Use 3.3 volts only. SDA to GPIO 21, and SCL to GPIO 22.

```cpp
#include <Adafruit_BMP280.h>
Adafruit_BMP280 bmp;
void setup(){Serial.begin(115200);Wire.begin(21,22);if(!bmp.begin(0x76))Serial.println("BMP280 not found");}
void loop(){Serial.printf("T=%.1f C  P=%.1f hPa  Alt=%.1f m\n",bmp.readTemperature(),bmp.readPressure()/100,bmp.readAltitude(1013.25));delay(1000);}
```

## Part 11: Sound Sensor KY-037

**Wiring:** Power it from 3.3 volts. AO goes to GPIO 34, and DO to GPIO 27.

```cpp
bool lamp=false;
void setup(){Serial.begin(115200);pinMode(27,INPUT);pinMode(2,OUTPUT);}
void loop(){if(digitalRead(27)){lamp=!lamp;digitalWrite(2,lamp);delay(300);} }   // clap switch
```

## Part 12: Rain Sensor Module

**Wiring:** Power it from 3.3 volts. AO goes to GPIO 35, and DO to GPIO 25.

```cpp
void setup(){Serial.begin(115200);pinMode(25,INPUT);}
void loop(){Serial.printf("Rain raw=%d %s\n",analogRead(35),digitalRead(25)==LOW?"RAINING":"dry");delay(500);}
```

## Part 13: Flame Sensor Module

**Wiring:** Power it from 3.3 volts. AO goes to GPIO 34, and DO to GPIO 26.

```cpp
void setup(){Serial.begin(115200);pinMode(26,INPUT);}
void loop(){if(digitalRead(26)==LOW)Serial.printf("FLAME! level=%d\n",analogRead(34));delay(100);}
```

## Part 14: Hall Effect Sensor A3144

**Wiring:** Power it from 3.3 volts. OUT goes to GPIO 4.

```cpp
volatile int count=0; void IRAM_ATTR hit(){count++;}
void setup(){Serial.begin(115200);pinMode(4,INPUT_PULLUP);attachInterrupt(4,hit,FALLING);}
void loop(){Serial.printf("Magnet passes: %d\n",count);delay(500);}
```

## Part 15: Touch Sensor TTP223

**Wiring:** Power it from 3.3 volts. SIG goes to GPIO 13.

```cpp
void setup(){Serial.begin(115200);pinMode(13,INPUT);pinMode(2,OUTPUT);}
void loop(){bool t=digitalRead(13);digitalWrite(2,t);if(t)Serial.println("Touched");delay(50);}
```

## Part 16: HX711 Load Cell Scale

**Wiring:** Power it from 3.3 volts. DT goes to GPIO 19 and SCK to GPIO 4.

```cpp
#include <HX711.h>           // "HX711" by Bogdan Necula
HX711 scale; float CAL=420.0;  // find with a known weight
void setup(){Serial.begin(115200);scale.begin(19,4);scale.set_scale(CAL);scale.tare();}
void loop(){Serial.printf("Weight: %.1f g\n",scale.get_units(5));delay(500);}
```

## Part 17: MAX30102 Pulse Oximeter

**Wiring:** It uses I2C. Power from 3.3 volts, SDA to GPIO 21, SCL to GPIO 22.

```cpp
#include <MAX30105.h>          // SparkFun MAX3010x library
#include <heartRate.h>
MAX30105 s; long last=0; float bpm=0;
void setup(){Serial.begin(115200);Wire.begin(21,22);s.begin(Wire,I2C_SPEED_FAST);s.setup();}
void loop(){long ir=s.getIR();if(checkForBeat(ir)){bpm=60000.0/(millis()-last);last=millis();Serial.printf("BPM: %.0f\n",bpm);}}
```

## Part 18: VL53L0X Laser Distance Sensor

**Wiring:** It uses I2C. Power from 3.3 volts, SDA to GPIO 21, SCL to GPIO 22.

```cpp
#include <Adafruit_VL53L0X.h>
Adafruit_VL53L0X lox;
void setup(){Serial.begin(115200);Wire.begin(21,22);lox.begin();}
void loop(){VL53L0X_RangingMeasurementData_t m;lox.rangingTest(&m,false);if(m.RangeStatus!=4)Serial.printf("%d mm\n",m.RangeMilliMeter);delay(100);}
```

## Part 19: BH1750 Light Sensor

**Wiring:** It uses I2C. Power from 3.3 volts, SDA to GPIO 21, SCL to GPIO 22.

```cpp
#include <BH1750.h>            // by Christopher Laws
BH1750 lux;
void setup(){Serial.begin(115200);Wire.begin(21,22);lux.begin();}
void loop(){Serial.printf("Light: %.0f lux\n",lux.readLightLevel());delay(500);}
```

## Part 20: MQ-135 Air Quality Sensor

**Wiring:** Power it from 5 volts. AO can reach 5 volts, so use a divider into GPIO 34.

```cpp
// AO -> 10k -> GPIO34 -> 20k -> GND. Warm up a few minutes; compare with fresh-air reading.
int base;
void setup(){Serial.begin(115200);delay(60000);base=analogRead(34);}
void loop(){int r=analogRead(34);Serial.printf("Air raw=%d (%s)\n",r,r>base*1.3?"POOR":"OK");delay(1000);}
```

## Part 21: ACS712 Current Sensor

**Wiring:** Power it from 5 volts. OUT can reach 5 volts, so use a divider into GPIO 34.

```cpp
// OUT -> 10k -> GPIO34 -> 20k -> GND (5A version: 185 mV/A, 2.5 V at 0 A)
float zero;
void setup(){Serial.begin(115200);long s=0;for(int i=0;i<200;i++)s+=analogReadMilliVolts(34);zero=s/200.0;}
void loop(){long s=0;for(int i=0;i<200;i++)s+=analogReadMilliVolts(34);float mv=(s/200.0-zero)*1.5;   // undo the divider
  Serial.printf("Current: %.2f A\n",mv/185.0);delay(500);}
```

## Part 22: Voltage Sensor Module

**Wiring:** S goes to GPIO 35 and minus to GND. The plus pin is not needed.

```cpp
void setup(){Serial.begin(115200);}
void loop(){float v=analogReadMilliVolts(35)/1000.0*5.0;Serial.printf("Input: %.2f V\n",v);delay(500);}   // max ~16 V on ESP32
```

## Part 23: LM35 Temperature Sensor

**Wiring:** Power it from 5 volts. VOUT goes to GPIO 34. The output stays low, so it is safe.

```cpp
void setup(){Serial.begin(115200);}
void loop(){long s=0;for(int i=0;i<10;i++)s+=analogReadMilliVolts(34);Serial.printf("T = %.1f C\n",s/10.0/10.0);delay(1000);}   // 10 mV per C
```

## Part 24: NTC Thermistor

**Wiring:** Power it from 3.3 volts. AO goes to GPIO 34, and DO to GPIO 25.

```cpp
// Module: VCC-NTC-AO-10k-GND assumed. Check your board; swap the formula if the NTC is on the low side.
const float R0=10000,B=3950,T0=298.15;
void setup(){Serial.begin(115200);pinMode(25,INPUT);}
void loop(){float v=analogReadMilliVolts(34)/1000.0;float r=10000*(3.3-v)/v;
  float t=1/(1/T0+log(r/R0)/B)-273.15;Serial.printf("T = %.1f C  alarm=%d\n",t,digitalRead(25));delay(1000);}
```

## Part 25: Water Level Sensor

**Wiring:** Plus goes to GPIO 25 as switched power, S to GPIO 35, and minus to GND.

```cpp
const int PWR=25, SIG=35;
void setup(){Serial.begin(115200);pinMode(PWR,OUTPUT);digitalWrite(PWR,LOW);}
void loop(){digitalWrite(PWR,HIGH);delay(10);int v=analogRead(SIG);digitalWrite(PWR,LOW);
  Serial.printf("Level raw=%d\n",v);delay(2000);}   // power only while reading: less corrosion
```

## Part 26: NEO-6M GPS Module

**Wiring:** Power it from 3.3 volts. Module TX goes to RX2, and module RX to TX2.

```cpp
#include <TinyGPSPlus.h>
TinyGPSPlus gps;
void setup(){Serial.begin(115200);Serial2.begin(9600,SERIAL_8N1,16,17);}   // RX2=16, TX2=17
void loop(){while(Serial2.available())gps.encode(Serial2.read());
  if(gps.location.isUpdated())Serial.printf("%.6f, %.6f  sats=%d\n",gps.location.lat(),gps.location.lng(),gps.satellites.value());}
```

## Part 27: RC522 RFID Reader

**Wiring:** SDA to D5, SCK to D18, MOSI to D23, MISO to D19, RST to D4, power 3.3 volts.

```cpp
#include <SPI.h>
#include <MFRC522.h>
MFRC522 rfid(5,4);   // SDA/SS=5, RST=4
void setup(){Serial.begin(115200);SPI.begin();rfid.PCD_Init();}
void loop(){if(!rfid.PICC_IsNewCardPresent()||!rfid.PICC_ReadCardSerial())return;
  Serial.print("UID:");for(byte i=0;i<rfid.uid.size;i++)Serial.printf(" %02X",rfid.uid.uidByte[i]);Serial.println();rfid.PICC_HaltA();}
```

## Part 28: Analog Joystick Module

**Wiring:** Power it from 3.3 volts. VRx to D34, VRy to D35, SW to D25 with pull-up.

```cpp
void setup(){Serial.begin(115200);pinMode(25,INPUT_PULLUP);}
void loop(){int x=analogRead(34)-2048,y=analogRead(35)-2048;if(abs(x)<200)x=0;if(abs(y)<200)y=0;   // dead zone
  Serial.printf("x=%5d y=%5d pressed=%d\n",x,y,digitalRead(25)==LOW);delay(100);}
```

## Part 29: KY-040 Rotary Encoder

**Wiring:** Power from 3.3 volts. CLK to D32, DT to D33, SW to D25.

```cpp
volatile int pos=0; int last;
void IRAM_ATTR tick(){int clk=digitalRead(32),dt=digitalRead(33);if(clk!=last){pos+=(dt!=clk)?1:-1;last=clk;}}
void setup(){Serial.begin(115200);pinMode(32,INPUT_PULLUP);pinMode(33,INPUT_PULLUP);pinMode(25,INPUT_PULLUP);last=digitalRead(32);attachInterrupt(32,tick,CHANGE);}
void loop(){static int p=-1;if(p!=pos){p=pos;Serial.println(p);}if(digitalRead(25)==LOW){pos=0;delay(200);}}
```

## Part 30: MAX6675 Thermocouple

**Wiring:** Power 3.3 volts. SCK to D18, CS to D5, SO to D19.

```cpp
#include <max6675.h>   // "MAX6675 library" by Adafruit
MAX6675 tc(18,5,19);    // SCK, CS, SO
void setup(){Serial.begin(115200);delay(500);}
void loop(){Serial.printf("T = %.2f C\n",tc.readCelsius());delay(1000);}   // needs >=220 ms between reads
```

## Part 31: TCS34725 Color Sensor

**Wiring:** It uses I2C. VIN to 3.3 volts, SDA to D21, SCL to D22.

```cpp
#include <Adafruit_TCS34725.h>   // "Adafruit TCS34725" library
Adafruit_TCS34725 tcs(TCS34725_INTEGRATIONTIME_50MS, TCS34725_GAIN_4X);
void setup(){Serial.begin(115200);if(!tcs.begin())Serial.println("TCS34725 not found");}
void loop(){float r,g,b;tcs.getRGB(&r,&g,&b);Serial.printf("R=%d G=%d B=%d\n",(int)r,(int)g,(int)b);delay(500);}
```

## Part 32: INA219 Power Monitor

**Wiring:** Load in series between Vin+ and Vin-. VCC to 3.3 volts, SDA to D21, SCL to D22.

```cpp
#include <Adafruit_INA219.h>   // "Adafruit INA219" library
Adafruit_INA219 ina;
void setup(){Serial.begin(115200);ina.begin();}
void loop(){float v=ina.getBusVoltage_V(),ma=ina.getCurrent_mA();Serial.printf("%.2f V  %.1f mA  %.1f mW\n",v,ma,ina.getPower_mW());delay(1000);}
```

## Part 33: DS3231 Real Time Clock

**Wiring:** It uses I2C. VCC to 3.3 volts, SDA to D21, SCL to D22.

```cpp
#include <RTClib.h>   // "RTClib" by Adafruit
RTC_DS3231 rtc;
void setup(){Serial.begin(115200);rtc.begin();if(rtc.lostPower())rtc.adjust(DateTime(F(__DATE__),F(__TIME__)));}
void loop(){DateTime t=rtc.now();Serial.printf("%04d-%02d-%02d %02d:%02d:%02d  %.2f C\n",t.year(),t.month(),t.day(),t.hour(),t.minute(),t.second(),rtc.getTemperature());delay(1000);}
```

## Part 34: SW-420 Vibration Sensor

**Wiring:** VCC to 3.3 volts, GND to GND, DO to D25.

```cpp
volatile int hits=0;
void IRAM_ATTR shake(){hits++;}
void setup(){Serial.begin(115200);pinMode(25,INPUT);attachInterrupt(25,shake,RISING);}
void loop(){int h=hits;hits=0;if(h>0)Serial.printf("Vibration! %d pulses\n",h);delay(500);}
```

## Part 35: MLX90614 IR Thermometer

**Wiring:** It uses I2C. VIN to 3.3 volts, SDA to D21, SCL to D22.

```cpp
#include <Adafruit_MLX90614.h>   // "Adafruit MLX90614" library
Adafruit_MLX90614 mlx;
void setup(){Serial.begin(115200);mlx.begin();}
void loop(){Serial.printf("Object %.2f C   Ambient %.2f C\n",mlx.readObjectTempC(),mlx.readAmbientTempC());delay(500);}
```

## License
MIT. Free to use in your classes and projects.