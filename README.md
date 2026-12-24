# Solar-Panel-Cleaning-System-
#include <Servo.h>

// --- Pin Definitions (matches your circuit) ---
const int SERVO_PIN = 7;

const int TRIG_PIN  = 8;
const int ECHO_PIN  = 9;

// Left motor (OUT1 / OUT2)
const int IN1 = 13;
const int IN2 = 12;

// Right motor (OUT3 / OUT4)
const int IN3 = 11;
const int IN4 = 10;

// --- Tuning Parameters ---
const int OBSTACLE_DIST = 25;   // Stop and scan if closer than 25 cm
const int SERVO_CENTER  = 90;   // Facing straight ahead
const int SERVO_LEFT    = 150;  // Safe left scan angle (avoids hard stop)
const int SERVO_RIGHT   = 30;   // Safe right scan angle (avoids hard stop)

const int REVERSE_TIME  = 300;  // ms to back up before turning
const int TURN_TIME     = 450;  // ms for roughly a 90-degree turn

Servo scanServo;

void setup() {
  // Set motor pins as outputs and stop immediately
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  stopMotors();

  // Set ultrasonic sensor pins
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  // Center the servo facing forward
  scanServo.attach(SERVO_PIN);
  scanServo.write(SERVO_CENTER);

  Serial.begin(9600);
  delay(1000);  // Brief pause before the robot starts moving
}

void loop() {
  int frontDist = getDistance();

  Serial.print("Front: ");
  Serial.print(frontDist);
  Serial.println(" cm");

  if (frontDist > OBSTACLE_DIST) {
    moveForward();
  } else {
    avoidObstacle();
  }

  delay(50);
}

// --- Obstacle Avoidance Routine ---
void avoidObstacle() {
  stopMotors();
  delay(150);

  // Back up slightly to give room to pivot
  moveBackward();
  delay(REVERSE_TIME);
  stopMotors();
  delay(150);

  // Look right and measure
  scanServo.write(SERVO_RIGHT);
  delay(400);
  int rightDist = getDistance();

  // Look left and measure
  scanServo.write(SERVO_LEFT);
  delay(500);
  int leftDist = getDistance();

  // Return sensor to center
  scanServo.write(SERVO_CENTER);
  delay(300);

  Serial.print("Left: ");
  Serial.print(leftDist);
  Serial.print(" cm | Right: ");
  Serial.print(rightDist);
  Serial.println(" cm");

  // Decide turn direction
  if (leftDist <= OBSTACLE_DIST && rightDist <= OBSTACLE_DIST) {
    // Blocked on both sides: turn around
    turnRight();
    delay(TURN_TIME * 2);
  } else if (leftDist > rightDist) {
    turnLeft();
    delay(TURN_TIME);
  } else {
    turnRight();
    delay(TURN_TIME);
  }

  stopMotors();
  delay(150);
}

// --- Ultrasonic Distance Measurement (in cm) ---
int getDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  // 25,000 us timeout (~4 m max) prevents the code from hanging on missed echoes
  long duration = pulseIn(ECHO_PIN, HIGH, 25000);

  if (duration == 0) {
    return 250;  // No echo received; treat path as clear
  }

  return (int)(duration * 0.0343 / 2.0);
}

// --- Motor Control Functions ---
void moveForward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void moveBackward() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void turnLeft() {
  // Pivot left: left wheel backward, right wheel forward
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void turnRight() {
  // Pivot right: left wheel forward, right wheel backward
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void stopMotors() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}
