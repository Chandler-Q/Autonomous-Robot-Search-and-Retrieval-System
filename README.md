# Autonomous-Robot-Search-and-Retrieval-System
FSM-based autonomous robot integrating odometry and magnetometer sensing. Features a complex 'Alignment Manoeuvre' algorithm that calculates dynamic waypoints to navigate behind the target, ensuring precise retrieval to the home base (0,0).

📖 Overview
The robot operates fully autonomously for a 4-minute duration. It navigates a set of pre-defined waypoints to sweep the arena. Upon detecting a magnetic target, it interrupts its navigation to execute a retrieval sequence.

Core Capabilities

Precision Navigation: Uses differential drive kinematics and PID control to travel between coordinates (x, y).

Magnetic Target Homing: Integrates LIS3MDL magnetometer to detect pucks and trigger state transitions.

Smart Alignment: Executes a "Back-off -> Flank -> Push" strategy to safely capture the puck.

Auto-Calibration: Performs a rotation routine at startup to calibrate Line Sensors (min/max) and Magnetometer (hard-iron offsets).

Score Counting: Detects when a puck is removed by the human operator and automatically resumes the search.

⚙️ Hardware & Pin Configuration
Platform: Pololu 3pi+ (ATmega32U4)

IMU: LIS3MDL Magnetometer (I2C)

Display: SH1106 OLED (for timer and status)

Component	Pin / Description
Left Motor	PWM: 10, Dir: 16
Right Motor	PWM: 9, Dir: 15
Encoders	Interrupt based (INT6 & PCINT0)
Line Sensors	A11, A0, A2, A3, A4 (Emitter: 11)
OLED	Software SPI (Pololu Library defaults)
🚀 Software Architecture
The system logic is controlled by a nested State Machine architecture:

1. High-Level Modes (HighMode)

MODE_NAV: Standard waypoint navigation. The robot moves through waypoints[NUM_POINTS].

MODE_ALIGN: Triggered by magnetometer detection. Hands control to the Alignment FSM.

MODE_BUMP: Fallback mode if collision sensors (simulated via IR) detect obstacles.

MODE_DONE: triggered after 240 seconds (4 minutes).

2. Alignment FSM (AlignStage)

This specific sequence ensures the robot gets behind the puck:

BACK_OFF: Robot reverses to clear the immediate area.

GOTO_BEHIND_E: Navigates to a pre-calculated "Attack Position" (behind_x, behind_y) specific to the current search zone.

ORIENT_HOME: Rotates to face the Home Base (0,0).

PUSH_HOME: Drives forward to deliver the puck.

WAIT_FOR_REMOVAL: Pauses until the magnetometer confirms the puck has been removed by a human, then increments score and resumes searching.

3. PID Control System

The motion control utilizes four distinct PID controllers (defined in PID.h):

pid_turn: For in-place rotation to target headings.

pid_dist: Controls linear velocity based on distance error.

pid_angle: Corrects heading error whilst moving forward.

pid_init: Used specifically during the calibration spin.

📂 Project Structure
├── src
│   ├── Autonomous...System.ino  # Main logic, FSM, and loop()
│   ├── Kinematics.h             # Odometry class (X, Y, Theta tracking)
│   ├── PID.h                    # Generic PID class implementation
│   ├── Motors.h                 # Low-level motor control wrapper
│   ├── Encoders.h               # Interrupt Service Routines for encoders
│   ├── LineSensors.h            # IR Array handling
│   ├── Magnetometer.h           # LIS3MDL wrapper
│   └── oled.h / lcd.h           # Display drivers
└── README.md
🛠️ How to Run
Dependencies:

Install Pololu3piPlus32U4 library.

Install LIS3MDL library.

Install PololuOLED library.

Calibration:

Place the robot on the arena surface.

Power on. The robot will perform a 360° spin. Ensure it crosses a black line and stays clear of external magnets during this phase.

Deployment:

The robot starts navigation immediately after calibration.

The OLED screen displays the elapsed time.

📝 License

MIT License

