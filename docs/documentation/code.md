#include <Adafruit_LiquidCrystal.h>

// --- LCD Setup (Tinkercad MCP23008) ---
// 0 = Address 32 (0x20), 1 = Address 33 (0x21)
Adafruit_LiquidCrystal lcdMain(0); // Screen 1: Main Timer & Info
Adafruit_LiquidCrystal lcdLaps(1); // Screen 2: Lap Times

// --- Existing Pin Definitions (UNCHANGED) ---
const int TRIG_PIN = 9;
const int ECHO_PIN = 10;

const int BTN_DIST_UP     = 2;
const int BTN_DIST_DOWN   = 3;
const int BTN_DIST_AUTO   = 4;
const int BTN_SET_LAP     = 5;
const int BTN_MODE        = 6;
const int BTN_RESET_LAPS  = 7;
const int BTN_START       = 8;
const int BTN_STOP        = 11;
const int BTN_RESET_TIMER = 12;

const int btnPins[9] = {
  BTN_DIST_UP, BTN_DIST_DOWN, BTN_DIST_AUTO,
  BTN_SET_LAP, BTN_MODE,      BTN_RESET_LAPS,
  BTN_START,   BTN_STOP,      BTN_RESET_TIMER
};
bool lastBtnState[9];

// --- Settings ---
const int DIST_STEP = 10;                    // 10 cm increments
const int MIN_DIST  = 10;                    // 10 cm minimum
const int MAX_DIST  = 400;                   // 400 cm (4m) HC-SR04 max
const unsigned long TRIGGER_COOLDOWN = 500;  // 0.5s minimum gap between passes

// --- State Variables ---
int targetDist = 100;
bool autoLapMode = true;
bool timerRunning = false;
bool objectInZone = false; // Prevents repeated triggering while object stays in front

unsigned long startTime = 0;
unsigned long elapsedTime = 0;
unsigned long lastTriggerTime = 0;
unsigned long lastSensorRead = 0;
unsigned long lastDisplayUpdate = 0;

int lapCount = 0;
unsigned long lap1Time = 0; // Most recent lap (cumulative)
unsigned long lap2Time = 0; // Previous lap (cumulative)

char timeBuf[12];

void setup() {
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  for (int i = 0; i < 9; i++) {
    pinMode(btnPins[i], INPUT_PULLUP);
    lastBtnState[i] = digitalRead(btnPins[i]);
  }

  lcdMain.begin(16, 2);
  lcdMain.setBacklight(1);
  lcdLaps.begin(16, 2);
  lcdLaps.setBacklight(1);

  updateLapsDisplay();
  updateMainDisplay(millis());
}

void loop() {
  unsigned long now = millis();

  // 1. Edge-detected button reads (triggers once per press)
  for (int i = 0; i < 9; i++) {
    bool currState = digitalRead(btnPins[i]);
    if (lastBtnState[i] == HIGH && currState == LOW) {
      handleButton(btnPins[i], now);
      delay(30); // Debounce
    }
    lastBtnState[i] = currState;
  }

  // 2. Check Ultrasonic Sensor every 60ms (Auto Mode)
  if (autoLapMode && (now - lastSensorRead >= 60)) {
    lastSensorRead = now;
    int currentDist = getDistanceCm();

    if (currentDist > 0 && currentDist <= targetDist) {
      // Only trigger if object just entered the zone
      if (!objectInZone && (now - lastTriggerTime > TRIGGER_COOLDOWN)) {
        objectInZone = true;
        lastTriggerTime = now;

        if (!timerRunning && elapsedTime == 0) {
          startTimer(now);
        } else if (timerRunning) {
          recordLap(now);
        }
      }
    } else if (currentDist == -1 || currentDist > targetDist + 5) {
      // Object has left the zone; ready for next pass
      objectInZone = false;
    }
  }

  // 3. Update Main Display every 100ms
  if (now - lastDisplayUpdate >= 100) {
    updateMainDisplay(now);
    lastDisplayUpdate = now;
  }
}

void handleButton(int pin, unsigned long now) {
  if (pin == BTN_DIST_UP) {
    targetDist = min(targetDist + DIST_STEP, MAX_DIST);
  } else if (pin == BTN_DIST_DOWN) {
    targetDist = max(targetDist - DIST_STEP, MIN_DIST);
  } else if (pin == BTN_DIST_AUTO) {
    int measured = getDistanceCm();
    if (measured >= MIN_DIST && measured <= MAX_DIST) {
      targetDist = measured;
    }
  } else if (pin == BTN_SET_LAP) {
    if (timerRunning) recordLap(now);
  } else if (pin == BTN_MODE) {
    autoLapMode = !autoLapMode;
  } else if (pin == BTN_RESET_LAPS) {
    resetLaps();
  } else if (pin == BTN_START) {
    startTimer(now);
  } else if (pin == BTN_STOP) {
    stopTimer(now);
  } else if (pin == BTN_RESET_TIMER) {
    resetTimer();
  }
}

// --- Timer & Lap Functions ---

void startTimer(unsigned long now) {
  if (!timerRunning) {
    timerRunning = true;
    startTime = now;
  }
}

void stopTimer(unsigned long now) {
  if (timerRunning) {
    elapsedTime += (now - startTime);
    timerRunning = false;
  }
}

void resetTimer() {
  timerRunning = false;
  elapsedTime = 0;
  startTime = 0;
}

void recordLap(unsigned long now) {
  // Cumulative split time from the main running clock
  unsigned long splitTime = elapsedTime + (now - startTime);

  lap2Time = lap1Time;
  lap1Time = splitTime;
  lapCount++;

  updateLapsDisplay();
}

void resetLaps() {
  lapCount = 0;
  lap1Time = 0;
  lap2Time = 0;
  updateLapsDisplay();
}

// --- Sensor & Display Functions ---

int getDistanceCm() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 25000);
  if (duration == 0) return -1;
  return duration * 0.034 / 2;
}

void formatTime(unsigned long ms) {
  unsigned long totalSec = ms / 1000;
  int mins = totalSec / 60;
  int secs = totalSec % 60;
  int tenths = (ms % 1000) / 100;
  sprintf(timeBuf, "%02d:%02d.%d", mins, secs, tenths);
}

void updateMainDisplay(unsigned long now) {
  unsigned long displayTime = timerRunning ? (elapsedTime + (now - startTime)) : elapsedTime;
  formatTime(displayTime);

  lcdMain.setCursor(0, 0);
  lcdMain.print("T:");
  lcdMain.print(timeBuf);
  lcdMain.print(timerRunning ? " RUN " : " STOP");

  lcdMain.setCursor(0, 1);
  lcdMain.print("D:");
  lcdMain.print(targetDist);
  lcdMain.print("cm  ");

  lcdMain.setCursor(10, 1);
  lcdMain.print(autoLapMode ? "AUTO  " : "MANUAL");
}

void updateLapsDisplay() {
  if (lapCount == 0) {
    lcdLaps.setCursor(0, 0);
    lcdLaps.print("Laps: Ready     ");
    lcdLaps.setCursor(0, 1);
    lcdLaps.print("                ");
    return;
  }

  formatTime(lap1Time);
  lcdLaps.setCursor(0, 0);
  lcdLaps.print("L");
  lcdLaps.print(lapCount);
  lcdLaps.print(": ");
  lcdLaps.print(timeBuf);
  lcdLaps.print("     ");

  lcdLaps.setCursor(0, 1);
  if (lapCount >= 2) {
    formatTime(lap2Time);
    lcdLaps.print("L");
    lcdLaps.print(lapCount - 1);
    lcdLaps.print(": ");
    lcdLaps.print(timeBuf);
    lcdLaps.print("     ");
  } else {
    lcdLaps.print("                ");
  }
}
