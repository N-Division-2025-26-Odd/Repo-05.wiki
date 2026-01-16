# Arduino code 
#include <WiFi.h>
#include <WebServer.h>
#include <ESP32Servo.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// WiFi credentials
const char* ssid = "Realme 13 Pro 5G";
const char* password = "Shashi123";

// Pins
const int relayPin = 5;
const int servoPin = 13;
const int greenLedPin = 12;
const int redLedPin = 14;
#define I2C_SDA 21
#define I2C_SCL 22

LiquidCrystal_I2C lcd(0x27, 16, 2);
WebServer server(80);
Servo myServo;
int servoAngle = 0;
bool motorRunning = false;
unsigned long lastLCDUpdate = 0;

// Function prototypes
void handleRoot();
void handleStart();
void handleBrake();
void handleServo();
void handleReset();
void handleStatus();

void setup() {
  Serial.begin(115200);
  
  // I2C - ULTRA SLOW SPEED + PULLUPS (FIXES RANDOM CHARS)
  Wire.begin(I2C_SDA, I2C_SCL);
  Wire.setClock(5000);  // 5kHz - ROCK SOLID
  
  // LCD INIT - STEP BY STEP
  lcd.init();
  lcd.backlight();
  delay(100);  // Stabilization
  
  // TEST LCD WITH SIMPLE TEXT FIRST
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("LCD TEST OK");
  lcd.setCursor(0, 1);
  lcd.print("I2C WORKING");
  delay(2000);
  
  // Hardware setup
  pinMode(relayPin, OUTPUT);
  pinMode(greenLedPin, OUTPUT);
  pinMode(redLedPin, OUTPUT);
  digitalWrite(relayPin, LOW);
  digitalWrite(greenLedPin, LOW);
  digitalWrite(redLedPin, HIGH);
  
  myServo.attach(servoPin);
  myServo.write(0);
  
  // WiFi
  lcd.clear();
  lcd.print("WiFi Connect");
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  
  lcd.clear();
  lcd.print("IP: ");
  lcd.print(WiFi.localIP());
  delay(2000);
  
  server.on("/", handleRoot);
  server.on("/start", handleStart);
  server.on("/brake", handleBrake);
  server.on("/servo", handleServo);
  server.on("/reset", handleReset);
  server.on("/status", handleStatus);
  server.begin();
}

void loop() {
  server.handleClient();
  
  // SAFE LCD UPDATE - SLOW AND STABLE
  if (millis() - lastLCDUpdate > 1000) {  // 1 second interval
    safeLCDUpdate();
    lastLCDUpdate = millis();
  }
}

void safeLCDUpdate() {
  lcd.clear();
  delay(10);  // Let LCD settle
  
  // SIMPLE TEXT ONLY - NO COMPLEX CHARS
  lcd.setCursor(0, 0);
  if (motorRunning) {
    lcd.print("MOTOR ON     ");
  } else {
    lcd.print("MOTOR OFF    ");
  }
  
  lcd.setCursor(0, 1);
  if (motorRunning) {
    lcd.print("BRAKE OFF S:");
    lcd.print(servoAngle);
  } else {
    lcd.print("BRAKE ON  S:");
    lcd.print(servoAngle);
  }
}

void handleRoot() {
  String html = "<!DOCTYPE html><html><head><title>Control</title>";
  html += "<meta name='viewport' content='width=device-width, initial-scale=1'>";
  html += "<style>body{font-family:Arial;text-align:center;margin:50px;}.button{padding:15px 30px;margin:10px;font-size:18px;cursor:pointer;border:none;border-radius:5px;}.start{background:#4CAF50;color:white;}.brake{background:#f44336;color:white;}.reset{background:#2196F3;color:white;}.slider{width:300px;height:40px;}</style>";
  html += "</head><body><h1>Motor Control</h1>";
  html += "<div id='status' style='background:#ffeb3b;padding:10px;'>Motor: OFF | Servo: 0</div>";
  html += "<p>Green=MotorON Red=MotorOFF LCD=Status</p>";
  html += "<button class='button start' onclick='startMotor()'>Start Motor</button>";
  html += "<button class='button brake' onclick='applyBrake()'>Stop Motor</button>";
  html += "<br><input type='range' min='0' max='180' value='0' class='slider' id='servoSlider' onchange='updateServo()'>";
  html += "<p>Angle: <span id='servoValue'>0</span></p>";
  html += "<script>function updateStatus(){fetch('/status').then(r=>r.text()).then(d=>document.getElementById('status').innerHTML=d);}";
  html += "function startMotor(){fetch('/start');updateStatus();}function applyBrake(){fetch('/brake');updateStatus();}";
  html += "function updateServo(){let a=document.getElementById('servoSlider').value;document.getElementById('servoValue').innerText=a;fetch('/servo?angle='+a);}";
  html += "setInterval(updateStatus,2000);updateStatus();</script></body></html>";
  server.send(200, "text/html", html);
}

void handleStart() {
  digitalWrite(relayPin, HIGH);
  digitalWrite(greenLedPin, HIGH);
  digitalWrite(redLedPin, LOW);
  motorRunning = true;
  myServo.write(0);
  server.send(200, "text/plain", "Motor ON");
}

void handleBrake() {
  digitalWrite(relayPin, LOW);
  digitalWrite(greenLedPin, LOW);
  digitalWrite(redLedPin, HIGH);
  motorRunning = false;
  myServo.write(90);
  server.send(200, "text/plain", "Motor OFF");
}

void handleServo() {
  if (server.hasArg("angle")) {
    servoAngle = constrain(server.arg("angle").toInt(), 0, 180);
    myServo.write(servoAngle);
  }
  server.send(200, "text/plain", "Servo OK");
}

void handleReset() {
  servoAngle = 0;
  myServo.write(0);
  server.send(200, "text/plain", "Reset OK");
}

void handleStatus() {
  server.send(200, "text/plain", "Motor: " + String(motorRunning ? "ON" : "OFF") + " | Servo: " + String(servoAngle));
}