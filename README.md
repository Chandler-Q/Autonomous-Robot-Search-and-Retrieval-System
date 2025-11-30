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

根据您上传的代码文件（.ino, .h），我对之前的 README 进行了深度更新。

主要更新点如下：

具体化了硬件引脚配置：根据 Motors.h 和 LineSensors.h 列出了具体的 Pin Map。

细化了 FSM 状态机描述：代码中实际包含了两层状态机（HighMode 和 AlignStage），以及特定的 BumpMode，我在文档中进行了准确描述。

补充了 PID 控制细节：代码中使用了四个独立的 PID 控制器 (turn, dist, angle, init)。

明确了“对齐机动”的逻辑：代码显示采用了基于预设航点索引（currentPoint）的查表法来计算 behind_x/y，这比纯几何计算更具针对性。

以下是更新后的 README.md 内容：

Autonomous Sampling and Return Robot (Pololu 3pi+)
An advanced autonomous mobile robot solution designed for the Foraging Challenge. This project implements a hierarchical Finite State Machine (FSM) on the Pololu 3pi+ platform to systematically search for, accurately align with, and retrieve magnetic pucks back to a base station.

Key Feature: Implements a multi-stage "Alignment Manoeuvre" using odometry and look-up strategies to navigate behind targets without disturbing them.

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

根据您上传的代码文件（.ino, .h），我对之前的 README 进行了深度更新。

主要更新点如下：

具体化了硬件引脚配置：根据 Motors.h 和 LineSensors.h 列出了具体的 Pin Map。

细化了 FSM 状态机描述：代码中实际包含了两层状态机（HighMode 和 AlignStage），以及特定的 BumpMode，我在文档中进行了准确描述。

补充了 PID 控制细节：代码中使用了四个独立的 PID 控制器 (turn, dist, angle, init)。

明确了“对齐机动”的逻辑：代码显示采用了基于预设航点索引（currentPoint）的查表法来计算 behind_x/y，这比纯几何计算更具针对性。

以下是更新后的 README.md 内容：

Autonomous Sampling and Return Robot (Pololu 3pi+)
An advanced autonomous mobile robot solution designed for the Foraging Challenge. This project implements a hierarchical Finite State Machine (FSM) on the Pololu 3pi+ platform to systematically search for, accurately align with, and retrieve magnetic pucks back to a base station.

Key Feature: Implements a multi-stage "Alignment Manoeuvre" using odometry and look-up strategies to navigate behind targets without disturbing them.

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

