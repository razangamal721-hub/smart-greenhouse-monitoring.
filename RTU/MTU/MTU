#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <SoftwareSerial.h>

LiquidCrystal_I2C lcd(0x27, 20, 4);
SoftwareSerial GSM(2, 3);
String h, t, ldr, lev, tds, ph;

void setup() {
  lcd.init(); // initialize the lcd
  lcd.backlight();
  Serial.begin(9600);
  GSM.begin(9600);
}

void loop() {
  // when characters arrive over the serial port...
  if (Serial.available()) {
    // wait a bit for the entire message to arrive
    delay(100);
    // clear the screen
    lcd.clear();
    // read all the available characters
    while (Serial.available() > 0) {
      String myString = Serial.readString();
      // int m = myString.length();
      String h = myString.substring(0, 2);
      String t = myString.substring(3, 5);
      String ldr = myString.substring(6, 8);
      String tds = myString.substring(9, 12);
      String ph = myString.substring(13, 14);
      String lev = myString.substring(15, 16);
      // String h = myString.substring(0, 2);
      // display each character to the LCD

      lcd.setCursor(0, 0);
      lcd.print("hum:");
      lcd.print(h);

      lcd.setCursor(0, 1);
      lcd.print("temp:");
      lcd.print(t);

      lcd.setCursor(0, 2);
      lcd.print("light:");
      lcd.print(ldr);

      lcd.setCursor(0, 3);
      lcd.print("tds:");
      lcd.print(tds);

      lcd.setCursor(10, 0);
      lcd.print("ph:");
      lcd.print(ph);

      lcd.setCursor(10, 1);
      lcd.print("lev:");
      lcd.print(lev);

      sendSMS();
    }
  }
}

void sendSMS() {
  GSM.println("AT+CMGF=1"); // Sets the GSM Module in Text Mode
  delay(1000); // Delay of 1000 milli seconds or 1 second
  GSM.println("AT+CMGS=\"+20\"\r"); // Replace +20 with mobile number
  delay(1000);
  GSM.println("Field data: ");
  GSM.print("Field humidity ");
  GSM.println(h);
  GSM.print("Field temperature ");
  GSM.println(t);
  GSM.print("Field light ");
  GSM.println(ldr);
  GSM.print("water tds ");
  GSM.println(tds);
  GSM.print("water ph ");
  GSM.println(ph);
  GSM.print("water level ");
  GSM.println(lev);
  delay(500);
  GSM.println((char)26); // ASCII code of CTRL+Z
  delay(1000);
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("data sent to user");
  delay(2000);
  lcd.clear();
}
