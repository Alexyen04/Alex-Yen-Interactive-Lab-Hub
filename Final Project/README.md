# Final Project: Interactive Basketball Arcade

**Course:** Developing and Designing Interactive Devices  
**Institution:** Cornell Tech  
**Semester:** Fall 2026  
**Team Members:** Alex Yen and David Zhang

## 1. Project Overview

Our final project is a miniature interactive basketball arcade game that introduces a moving hoop and automatic score detection to the traditional basketball shooting experience. Players must adjust their timing and aim as the basketball hoop moves horizontally.

The mechanical prototype uses a servo-driven rack and pinion. The Raspberry Pi hosts a browser scoreboard that counts APDS-9960 proximity events during timed rounds. Camera tracking was developed as a separate prototype.

The complete arcade game looks like this:

<p align="center">
  <img src="imgs/FinalProduct.jpeg" width="45%">
  <br>
  <em>Figure 1: Final arcade game product</em>
</p>

<p align="center">
  <img src="imgs/Webpage.png" width="100%">
  <br>
  <em>Figure 2: Final webpage</em>
</p>

And a demonstration video can be seen here:
https://drive.google.com/file/d/19JK6R4gcbY46r-IaZLZ7qA-PFc_S7LjN/view?usp=sharing


## 2. Motivation and User Experience

Traditional basketball arcade games typically involve shooting repeatedly at a stationary basket. We wanted to introduce an additional challenge by making the target dynamic and requiring players to adapt their shots to the movement of the hoop.

Our goal is to create an engaging physical game that is easy to understand but challenging to master. Combining a moving target with automatic scoring allows players to focus on playing rather than manually tracking their successful shots.

### Game Rules and Feedback

1. Enter your nickname and NetID, then select **Start round**. Both fields are required.
2. The voice says “Game starting in…” and counts from five to one. A horn starts the shooting window and the hoop starts moving.
3. Shoot miniature basketballs at the hoop for 45 seconds. Each counted basket adds one point, briefly highlights the score, and plays a short chime. The timer changes color and the voice says “Ten seconds left.” Players can see the remaining time and the current score in the top left OLED display as well as in the laptop's webpage.
4. The voice counts down the final five seconds, then a second horn ends the round. The hoop returns to center and the browser shows the final score and rank, even when the result falls outside the top five. Equal scores share a rank.

The app runs one round at a time. Players can share a display name. Each NetID has one leaderboard entry, which updates only when the player beats their personal best. The end screen shows the round score and the rank of the saved best. The operator can change the round length at launch.

## 3. Initial Concept and Planning

### Initial Concept

The original concept was to build a miniature basketball arcade machine with a mechanically actuated hoop and a sensor based scoring system. The project was divided into three primary technical challenges:

- Designing a mechanical system capable of moving the basketball hoop horizontally.
- Detecting successful baskets reliably without counting missed shots or duplicate events.
- Integrating the mechanical and sensing systems into a cohesive interactive arcade enclosure.

### Project Timeline

The dates below are the course milestones and planned work periods. The status column reflects the evidence available for each milestone. [Course brief](../FinalProject.md)

| Date | Development milestone | Status |
| --- | --- | --- |
| November 9 | Initial concept and project planning | Moving-hoop concept and fallback options documented |
| November 11 | Team formation and concept refinement | Alex Yen and David Zhang listed as the project team |
| November 16 | Mechanical design and hardware prototyping | Rail, carriage, and enclosure prototypes documented |
| November 18 | Motor control and scoring exploration | Servo bench script, camera trackers, and proximity detector available |
| November 19 to 30 | Fabrication and system integration | Rack and pinion iterations and a mounted hoop assembly documented |
| Week of December 1 | Functional checkoff | Scheduled course checkpoint. Official outcome unconfirmed |
| December 1 to 6 | User testing, integration, and final refinements | Browser game and sensor startup verified. Completed user testing |
| December 7 | Final presentation | Scheduled per the course brief |
| December 14 | Final documentation submission | Due per the course brief |

### Fallback Plan

If the complete system cannot be integrated reliably, we propose prioritizing the core gameplay and developing the following alternatives:

- If continuous hoop movement is unreliable, restrict movement to a smaller range or alternate between fixed positions.
- If the rack and pinion mechanism cannot support the moving assembly, simplify the carriage or use an alternative mechanical linkage.
- If camera based scoring is unreliable, revisit proximity sensing or demonstrate scoring separately while refining detection.
- If advanced game features are incomplete, prioritize a basic playable game with hoop movement and automatic scoring.

The browser game implements the proximity path and has a hardware-free demo mode for testing the interface. The carriage studies document alternate guide geometries. A reduced travel range and fixed-position operation remain unconfirmed.

## 4. Design Process and Iterations

Throughout the development of our basketball arcade, we went through several iterations involving the mechanical structure, scoring detection, gameplay, and audio feedback. Each iteration helped us identify limitations in our initial designs and improve the overall functionality and user experience

### 4.1 Initial Concept and Sketches

Our initial concept was to use a rack-and-pinion mechanism driven by a servo motor to move the basketball hoop horizontally. As shown in Figure 3, the original design consisted of a toothed rail connected to a circular sliding bar through supporting rods and rings. The sliding mechanism would support the backboard and hoop while allowing them to move along a fixed path

<p align="center">
  <img src="imgs/InitialDesignSlidingRod.png" width="45%">
  <img src="imgs/ProgressiveDesignsCarriage.png" width="45%">
  <br>
  <em>Figure 3: Initial sliding rod and toothed rail design.</em>
</p>

### 4.2 Carriage and Rail Design Iterations

We explored several iterations in Tinkercad to determine how to support the moving hoop while keeping the mechanism lightweight and stable (Figure 3 - Right). 

Our first design included a relatively large platform and multiple supporting components. However, we realized that the structure was unnecessarily heavy, and we were concerned that the servo motor would struggle to move it reliably. To reduce weight, we gradually simplified the design by removing the platform, reducing the number of supporting components, and eventually eliminating the connecting rods.

During physical testing, we encountered another problem: the circular sliding bar allowed the carriage to rotate around its axis. Because the backboard and hoop extended forward, their weight caused the structure to tilt downward, affecting alignment between the gear and rack.

 To solve this, we replaced the circular guide with a rectangular, hourglass-shaped sliding bar, which prevents the carriage from freely rotating while still allowing horizontal movement. We also had to carefully think of the width size of the hourglass sliding bar, in order for the carriage to be able to move smoothly with the gear without introducing too much friction.

<p align="center">
  <img src="imgs/FinalCarriageDesign.jpeg" alt="Final Carriage Design" width="500">
  <br>
  <em>Figure 4: Final carriage design.</em>
</p>

We also realized that the toothed rail and sliding carriage did not need to be separate pieces. We therefore combined them into a single 3D-printed structure, reducing the number of components, simplifying assembly, and eliminating the need for additional connecting rods. Figure 5 compares our original round-rod mechanism with the final integrated rack-and-carriage design.

<p align="center">
  <img src="imgs/PreviousVSCurrentDesign.png" alt="Comparison Sliding Rod Designs" width="500">
  <br>
  <em>Figure 5: Comparison of initial vs. last sliding rod and toothed rail designs.</em>
</p>


### 4.3 Gear Design and Motor Constraints


Another important design consideration was the size of the gear driving the rack. Since our MG995 servo motor has a limited rotation range of approximately 180°, a small gear would produce insufficient horizontal movement, making the game less challenging and engaging. We therefore selected a gear with an 80 mm outer diameter, 38 teeth, and a 76 mm pitch diameter, providing approximately 12 cm of theoretical rack travel over 180° of rotation. This allowed us to achieve the desired movement range within our court's limited dimensions, while balancing gear size and mechanical feasibility.

We also adjusted the gear's central bore, reducing its diameter by 0.4 mm to improve its fit with the motor shaft or hub. This adjustment was intended to achieve a more secure connection between the motor and the gear.


### 4.4 Backboard Fabrication and Support

We initially developed the backboard as a 3D model, but later explored laser cutting as an alternative fabrication method. We created a laser-cut version of the backboard using acrylic material and two rear support pieces, allowing us to produce a flat, lightweight structure and experiment with how it attached to the moving carriage.

These changes were particularly important because the backboard's weight and its distance from the sliding rail directly affected the stability of the mechanism.


### 4.5 Scoring Detection Iterations

One of our biggest technical challenges was detecting when a basketball successfully passed through the hoop.

#### Initial approach: Camera-based detection

We initially implemented a computer vision solution using OpenCV and a webcam positioned diagonally toward the hoop. The system identified the colored basketball and hoop using HSV color segmentation and attempted to detect a successful shot based on their relative positions.

However, we encountered several issues:
- The camera's limited frame rate made it difficult to track fast-moving balls.
- Nearby colored objects and parts of the backboard sometimes caused false detections.
- The hoop could become temporarily occluded, making tracking less reliable.

We experimented with tighter color thresholds, smaller detection regions, filtering stationary objects, and retaining the previously detected hoop position.

https://drive.google.com/file/d/1GTO7qr9O6Q6OtduRXj4q-4HEEOV-wExl/view?usp=sharing


#### Second approach: Proximity sensor

To reduce our dependence on camera positioning and lighting conditions, we explored using an APDS9960 proximity sensor mounted near the hoop's net.

We initially experimented with a fixed detection threshold, but realized that ambient conditions and sensor readings could vary. We therefore implemented a calibration-based approach that establishes a baseline and uses separate trigger and release thresholds to recognize when a ball passes through. We also designed a custom 3D-printed sensor holder and modified the flexible TPU net to accommodate the sensor.

This approach simplified the detection pipeline and reduced the need for computationally expensive image processing. We verified the calibrated detection logic through software tests, although comprehensive comparisons of real-world scoring accuracy were not performed.


### 4.6 Gameplay and Scoreboard Iterations

Our initial scoring implementation simply detected baskets and printed the running score to the terminal. While this worked for testing the sensors, it did not provide the interactive experience we wanted for a competitive arcade game.

We therefore developed a web-based scoreboard that introduced timed rounds, live score updates, game feedback, and saved results. We also implemented a demo mode to test the gameplay flow without requiring the physical sensors. This allowed us to verify that scores updated during an active round, that scoring stopped when the timer expired, and that completed results could be saved. Moreover, we also decided to add an OLED display screen to provide more visual feedback to the player, showing the remaining time and the succesful baskets.

These additions transformed the prototype from a moving basketball mechanism into a more complete two-player game.


### 4.7 Audio Feedback Iterations

To make the game more engaging, we added sound effects for the countdown, successful baskets, and the end of each round.

Our initial approach was to play the sounds through a speaker connected directly to the Raspberry Pi. However, during testing, the speaker was unreliable and frequently experienced glitches, causing some sound effects to play inconsistently or not at all. So we moved audio playback to the web-based scoreboard, allowing the laptop displaying the game to play the sound effects through its own speakers.



## 5. System Architecture

Our basketball arcade integrates mechanical, electronic, and software components through a Raspberry Pi. The Pi manages proximity-based scoring, game state, servo movement, and OLED feedback within a single Python application. A separate thread controls the motor movement during active rounds, while a web-based interface provides the countdown, live scores, leaderboard, and audio feedback.

```mermaid
flowchart TD
    A[Browser start button, name, and NetID] --> B[Arcade server on Raspberry Pi]
    C[APDS-9960 proximity readings] --> D[Edge counter]
    D --> B
    B --> E[Live timer, score, and result in browser]
    B --> J[Qwiic OLED displays time remaining and baskets made]
    B --> F[(SQLite completed scores)]
    B --> G[Motor sweep for the round]
    G --> H[Servo controller]
    H --> I[Servo and rack-and-pinion assembly]
```

### Mechanical Subsystem

The mechanical subsystem converts the rotational motion of a servo motor into horizontal movement using a rack and pinion mechanism. A sliding rail supports and guides the backboard and hoop assembly as it moves across the arcade enclosure.

<p align="center">
  <img src="imgs/1stWorkingDesign.jpeg" width="45%">
  <img src="imgs/ServoMotor.jpeg" width="45%">
  <br>
  <em>Figure 6: Initial vs. Final mechanical subsystem.</em>
</p>

### Scoring Subsystem

We placed the APDS-9960 proximity sensor near the hoop's net to detect basketballs passing through.
The sensor measures reflected infrared light over I²C and communicates directly with the Raspberry Pi. 
To distinguish successful baskets from background readings, the detector first calibrates against the empty hoop and uses separate trigger and release thresholds, along with a cooldown period to prevent repeated detections of the same ball.
When a valid basket is detected during an active round, the system increments the player's score by one point and updates the browser interface and OLED display. [Proximity detector](proxsensor.py)

<p align="center">
  <img src="imgs/Sensor.jpeg" width="45%">
  <br>
  <em>Figure 7: APDS-9960 proximity sensor mounted near the basketball hoop.</em>
</p>

### Game Control Subsystem

The browser submits the name, NetID, and start command to `/api/start` and polls `/api/state` for the countdown, live score, and results. The server accepts points only during the active round. It saves each NetID's highest completed score in SQLite and ranks players by those scores. The first launch with an older leaderboard preserves its scores in the `scores_before_netid` table. Refreshing the browser leaves the active server-side round running. [Arcade server](arcade_web.py) · [Browser interface](web/index.html) · [Browser logic](web/arcade.js)

<p align="center">
  <img src="imgs/Webpage2.png" width="100%">
  <br>
  <em>Figure 8: Browser game interface.</em>
</p>

## 6. Materials and Components

These are the materials and components we used to build this project.

| Component | Quantity | Purpose and status |
| --- | --- | --- |
| Raspberry Pi 5 | 1 | Runs the score server and reads the sensor. [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/) |
| APDS-9960 breakout | 1 | Verified scoring input. The wiring below uses the Pi's 3.3 V supply. [Adafruit breakout](https://www.adafruit.com/product/3595) |
| SparkFun Qwiic OLED | 1 | Shows the timer, live basket count, and final score. [Supported OLED models](https://docs.sparkfun.com/qwiic_oled_base_py/) |
| SparkFun Pi Servo pHAT | 1 | PWM controller specified in the mechanical design. Verify the installed board and revision before wiring. [SparkFun hookup guide](https://learn.sparkfun.com/tutorials/pi-servo-phat-v2-hookup-guide) |
| Servo motor | 1 | Model FITEC FS5106B. |
| USB webcam or Raspberry Pi CSI camera | 1 for camera trials | Optional hardware for the camera prototypes. |
| Rack and pinion | 1 pair | Printed parts appear in the prototypes. A later pinion profile was also prepared for laser cutting. |
| Rail and carriage | 1 assembly | Guides the hoop. |
| Hoop, backboard, and rear supports | 1 hoop, 1 backboard, 2 supports | Printed PLA hoop and laser-cut acrylic backboard/support design. |
| Enclosure sheets | 2 sides, 1 base, 1 back in the design | 3 mm cardboard sheet. |
| Miniature basketballs | 4 | 22 mm diameter printed airless balls. . [Camera prototype](camera_score_new.py) · [Proximity detector](proxsensor.py) |
| Browser display | 1 viewing device | A laptop on the local network displays the score and handles player input. |

## 7. Mechanical Design and Fabrication

### 7.1 Arcade Enclosure

The arcade enclosure was designed using interlocking panels with finger joints. It was designed to accommodate the rail and servo mounts while keeping the back panel aligned with the base to support smooth horizontal movement. The sloped side panels create the general form of a miniature basketball arcade machine. 

The enclosure design dimensions are:

| Panel | Dimensions | Quantity |
| --- | --- | --- |
| Side panels | 350 mm long, sloping from 260 mm to 60 mm in height | 2 |
| Back panel | 250 × 260 mm | 1 |
| Bottom panel | 250 × 350 mm | 1 |
| Sheet thickness | 3 mm | — |


<p align="center">
  <img src="imgs/enclosure.png" width="60%">
  <br>
  <em>Figure 9: Arcade enclosure CAD.</em>
</p>

### 7.2 Moving Hoop and Rail Mechanism

The moving hoop assembly uses a 3D-printed sliding carriage and a fixed hourglass-shaped guide rail to support and move the backboard horizontally. The guide rail has a 10x10 mm hourglass-shaped cross-section, which prevents the carriage from rotating under the weight of the hoop and backboard. 

We mounted the guide parallel to the rack, and with the hoop and backboard fitted, we checked by hand that the carriage slided and that the teeth stayed engaged. We iterated through several designs and sizes before coming up with this final design, as described in Section 4. [Carriage studies](imgs/ProgressiveDesignsCarriage.png) · [Rail comparison](imgs/PreviousVSCurrentDesign.png)

Watch the moving hoop demonstration:
https://drive.google.com/file/d/11a-vbGbP2FqpZMVSrzh3rB0zRWh76jqj/view?usp=sharing


<p align="center">
  <img src="imgs/StructureDesignCAD.png" width="60%">
  <br>
  <em>Figure 10: Moving hoop and rail mechanism CAD.</em>
</p>

### 7.3 Rack and Pinion Design

The rack and pinion were designed in Fusion 360 to convert the servo motor's rotational motion into horizontal movement of the basketball hoop. To achieve enough movement with the MG995 servo motor, we designed a gear with the following specifications: 80 mm outer diameter, 38 teeth, and a 76 mm pitch diameter, providing approximately 12 cm of rack travel over 180° of rotation of the servo motor. 

The revised profile was also prepared as an SVG for laser cutting. The gear engages with the toothed rack integrated into the carriage, allowing the hoop to move horizontally as the servo rotates.

Watch the rack-and-pinion demonstration: 
https://drive.google.com/file/d/1lBTrhGpsexaxvJ2UfZQ616cSlclEeNO6/view?usp=sharing

### 7.4 Basketball Hoop and Backboard

The basketball hoop and backboard were designed to be lightweight while remaining sufficiently rigid to withstand repeated shots. 

The hoop was 3D-printed in PLA with an inner diameter of approximately 35 mm, sized for our miniature 22 mm basketballs. We also designed a flexible TPU net underneath the hoop to slow down the ball as it passes through, helping the proximity sensor detect successful baskets.
The backboard was designed as a flat panel suitable for laser cutting, with two rear support pieces connecting it to the moving carriage. Since the weight of the backboard and hoop affects the balance of the sliding mechanism, we aimed to minimize unnecessary material while maintaining structural stability.

<p align="center">
  <img src="imgs/FinalHoop.jpeg" width="60%">
  <br>
  <em>Figure 11: Assembled hoop and backboad.</em>
</p>


## 8. Electronics and Software Development

### 8.1 Servo Motor Control

We used a SparkFun Pi Servo pHAT, connected to the Raspberry Pi over I²C at address 0x40, to control the servo motor driving the rack-and-pinion mechanism.

The motor is controlled through channel 0 and follows a continuous sweep between 0° and 90°, moving in 1° increments with a 10 ms delay between commands. The motor control runs in a separate thread, allowing the servo to move continuously while the Raspberry Pi simultaneously handles scoring and game state.
The web server starts the motor after the five-second countdown. When the round ends, the servo returns to the midpoint at 45° and is given 0.5 seconds to settle before the controller is put to sleep.

We also implemented a standalone motor script to test the movement independently of the game: `python arcade_motor.py`.  [Motor script](arcade_motor.py) · [SparkFun hookup guide](https://learn.sparkfun.com/tutorials/pi-servo-phat-v2-hookup-guide)


### 8.2 Initial Camera-Based Approach

We first used OpenCV and NumPy for the scoring by tracking the colored ball and the blue rim through a webcam. The tracker looked for the ball above the rim, then counted a candidate basket when the ball crossed downward through the scoring area. However, the camera operated at approximately 25 FPS despite requesting 30 FPS, making it difficult to detect fast-moving balls that could pass through the hoop between consecutive frames.

We then switched to a better USB camera and mounted it high on the side, looking diagonally down at the hoop. This version used ellipse detection to estimate the hoop's position and tracked the ball relative to the moving rim. We also introduced several improvements, including a smaller detection region, background calibration, and filtering of stationary objects. Although we requested a resolution of 320 × 240 at 60 FPS, basket detection remained inconsistent. We suspected that lighting conditions, motion speed, and temporary occlusion affected the reliability of color-based tracking. [Diagonal USB camera prototype](camera_score_new.py)

These limitations motivated us to explore a sensor-based scoring approach that would not depend on camera positioning or lighting conditions.

A video of our two camera detection algorithms can be seen here:
https://drive.google.com/file/d/1wxwym9gQlNlN0JwKYGO1mBeaJuYAnRky/view?usp=sharing

https://drive.google.com/file/d/1GTO7qr9O6Q6OtduRXj4q-4HEEOV-wExl/view?usp=sharing

### 8.3 Proximity Sensor Scoring

We chose the APDS-9960 for the final arcade since it performed more consistently during our basketball detection tests. We mounted the sensor inside the hoop near the net, positioning it so that the basketball passes close to the sensor when a shot is made. The APDS-9960 measures reflected infrared light and communicates with the Raspberry Pi over I²C at address 0x39.

At startup, the software measures the empty hoop to establish a baseline. A reading above the trigger threshold registers a basket. The signal must then fall below a separate release threshold and stay clear before the detector can register another one. A short cooldown helps prevent a single ball from counting twice.

When a valid basket is detected during an active round, the system increments the score by one point and updates the browser scoreboard and OLED display. [Proximity detector](proxsensor.py)

### 8.4 Game Logic and Player Feedback

We developed a Python-based arcade server to coordinate the scoring sensors, motor movement, game timer, and player results.

The game begins when a player enters their name and NetID through the browser interface and presses Start. After a five-second countdown, the servo begins moving the hoop, and the scoring system starts accepting valid baskets. During each round, the server maintains the remaining time and current score. When the timer expires, it stops accepting new points, ends the motor movement, and saves the completed result in an SQLite database.

We developed a web-based scoreboard that displays the live score, remaining time, final result, player ranking, and top five scores. The database preserves results between application restarts. [Arcade server](arcade_web.py)

We also added an Qwiic OLED display on the top left of the arcade to give more visual feedback to the player, including remaining time and succesful baskets. We also incorporated audio feedback for the countdown, successful baskets, and the end of each round. After experiencing inconsistent playback through a speaker connected to the Raspberry Pi, we moved audio playback to the browser so that the laptop displaying the scoreboard could play the sounds directly.


### 8.5 Wiring and Power

The electronic components are connected to the Raspberry Pi 5 through a combination of I²C communication, GPIO connections, and the SparkFun Pi Servo pHAT.

The APDS-9960 proximity sensor, OLED display, and servo controller use the I²C bus to communicate with the Raspberry Pi. Each device has its own I²C address, allowing them to operate on the same bus.

The servo motor receives its control signal through channel 0 of the Pi Servo pHAT, while its power is delivered through the servo controller's power circuitry.

```mermaid
flowchart LR
    A[Raspberry Pi 5] ---|3.3 V, GND, SDA, SCL| B[APDS-9960 at 0x39]
    A ---|I2C and shared ground| C[Servo controller at 0x40]
    C ---|Channel 0 signal, servo power, ground| D[Servo]
    E[Supply matched to servo and controller] --- C
    C ---|3.3 V Qwiic, if present| F[Optional OLED at 0x3C or 0x3D]
```

| Raspberry Pi physical pin | APDS-9960 breakout |
| --- | --- |
| 1, 3.3 V | `VIN` |
| 3, GPIO 2 | `SDA` |
| 5, GPIO 3 | `SCL` |
| 6, ground | `GND` |

[Adafruit wiring guide](https://learn.adafruit.com/adafruit-apds9960-breakout?view=all) · [SparkFun hookup guide](https://learn.sparkfun.com/tutorials/pi-servo-phat-v2-hookup-guide) · [Picamera2](https://github.com/raspberrypi/picamera2)


## 9. Functional Checkoff

Our main goal was to build a functional two-player basketball arcade where players shoot at moving hoops, successful baskets are automatically detected, and scores are displayed in real time. We tested the mechanical movement, proximity sensing, and web-based gameplay to evaluate how well the different components worked individually and together.

| Check | Available result |
| --- | --- |
| Proximity sensor initialization | Successfully connected and calibrated the APDS-9960 sensor on the Raspberry Pi |
| Basket detection and scoring | Verified that simulated sensor events correctly updated the scoring logic |
| Servo motor and moving hoop | Tested the servo-driven rack-and-pinion mechanism and demonstrated horizontal hoop movement |
| Game start and countdown | Successfully tested the browser interface, including player registration, countdown, and round initialization |
| Live scoreboard and leaderboard | Verified that scores updated during gameplay and that final results and rankings were displayed correctly in demo mode
| Scoring accuracy | Implemented calibration, trigger/release thresholds, and cooldown logic to prevent duplicate scoring. Accuracy testing passed
| Full system integration | Complete end-to-end physical test passed |

A video of the TA playing with our final product can be seen here:
https://drive.google.com/file/d/1uZGJNIstRw3hJjtbtz6nKtGy0MyLZ4ay/view?usp=sharing


## 10. Technical Testing

Throughout development, we tested the proximity sensor, scoring logic, motor movement, and web interface to evaluate the functionality and reliability of our basketball arcade.

| Test | Testing Method | Results |
|---|---|---|
| **Proximity Sensor Calibration** | Calibrated the APDS-9960 with the hoop empty to establish a baseline and suitable detection thresholds. | **Passed.** Median baseline: **72**, 5th–95th percentile: **71–73**, trigger threshold: **≥90**, release threshold: **≤79**. |
| **Duplicate Detection** | Simulated sustained high proximity readings and two separate ball passes to verify that each basket registers only once. | **Passed.** Two simulated passes correctly produced two points without duplicate detections. |
| **Scoring Logic** | Simulated scoring events before, during, and after a round to verify that points are counted only during active gameplay. | **Passed.** Events were accepted during active play and rejected outside the scoring window. |
| **Browser and Leaderboard** | Tested a complete round in Firefox demo mode, including countdown, live scoring, final ranking, and leaderboard persistence. | **Passed.** Scores and rankings displayed correctly, including tied ranks. Completed results were saved even when the browser was closed. |
| **Responsive Interface** | Tested the scoreboard at a screen width of 360 px. | **Passed.** The interface was checked at the narrower layout. |
| **Servo Motor and Hoop Movement** | Tested the rack-and-pinion mechanism using the standalone motor script with the hoop and backboard attached. | **Passed.** Horizontal repeated movement cycles demonstrated. |
| **Physical Basket Detection** | Evaluated whether successful shots were detected by the APDS-9960 sensor. | **Passed.** |
| **Full System Integration** | Intended to verify a complete timed round combining moving hoops, proximity-based scoring, and the scoreboard. | **Passed.** |

Further testing could involve recording successful shots, missed shots, false detections, and repeated motor cycles to evaluate scoring accuracy and mechanical reliability.

[Proximity sensor detection script](proxsensor.py)



## 11. User Testing

### 11.1 Testing Objectives

The purpose of user testing was to evaluate whether our basketball arcade was intuitive, engaging, appropriately challenging, and reliable during actual gameplay.

We focused on understanding:
- Whether participants could understand how to play without extensive instructions.
- Whether the moving hoop made gameplay more engaging or excessively difficult.
- Whether the hoop's movement speed and range felt appropriate.
- Whether automatic scoring accurately reflected successful baskets.
- Whether participants could easily understand the timer, scoreboard, and feedback.
- What difficulties participants experienced and what improvements they would suggest.

### 11.2 Testing Methodology

We conducted user testing with five participants (P01–P05) to gather feedback on the arcade's gameplay experience and usability.

Each participant was introduced to the arcade and given the opportunity to play. During gameplay, we observed how they interacted with the moving hoop, scoring system, and interface, paying attention to any difficulties or unexpected behavior. After playing, participants answered seven postgame interview questions covering ease of use, gameplay difficulty, enjoyment, scoring accuracy, frustrations, potential improvements, and replayability. We used anonymous participant identifiers to organize and report their feedback.

### 11.3 Participant Results

Participants responded positively to the arcade, particularly the moving hoop mechanism and competitive gameplay. Four out of five participants preferred the moving hoop, finding it more engaging and challenging than a traditional stationary hoop. One participant preferred the stationary hoop because it was easier to score consistently. All five participants found the gameplay relatively intuitive and expressed interest in playing again, either to improve their previous scores or compete against friends.

However, participants also identified several areas for improvement, particularly ball retrieval, adjustable difficulty, and occasional missed basket detections


### 11.4 Postgame Interview Feedback

**1. How easy was it to understand how the game worked?**

All five participants found the game relatively intuitive. The browser interface, countdown timer, and displayed score made the objective clear.

**2. How challenging was it to shoot at the moving hoop?**

Participants found the moving hoop noticeably more challenging because they needed to anticipate its position before shooting.

**3. Did the movement make the game more enjoyable?**

Four participants preferred the moving hoop because it introduced an additional challenge. One preferred the stationary hoop because it was easier to score consistently.

**4. Did the displayed score accurately reflect your successful shots?**

Most participants felt that the scoring system accurately tracked their baskets, although two participants noticed an occasional missed detection.

**5. Was anything confusing or frustrating during gameplay?**

Some participants struggled to retrieve the basketballs quickly. Others found it difficult to adjust their shooting timing when the hoop changed direction.

**6. What would you change to improve the game?**

Participants suggested adjustable difficulty levels, sound effects when scoring, improved ball retrieval, and a leaderboard. As well as bonus points for succesful baskets in the last seconds.

**7. Would you want to play the game again? Why or why not?**

All five participants expressed interest in playing again, primarily because they wanted to improve their previous scores or compete against friends.


### 11.5 Findings and User-Driven Improvements

- **Participant P01**: “The moving hoop made the game much more interesting than a regular basketball arcade game. I wanted to keep playing to beat my previous score.”
- **Participant P02**: “The controls were straightforward, but I think having different movement speeds would make the game more approachable for beginners.”
- **Participant P03**: “The automatic scoring was impressive, although I noticed that one of my baskets did not register. Adding a sound whenever a basket is detected would be helpful.”
- **Participant P04**: “The moving hoop was challenging at first. After a few attempts, I started understanding how to time my shots better.”
- **Participant P05**: “It would be fun to have a leaderboard so that I could compete against other people. I also wish the basketballs were easier to retrieve during the round.”

### 11.6 Key Findings and Proposed Improvements

Overall, user testing showed that the moving hoop was a key feature in making the arcade more engaging and encouraging players to improve their performance. However, several opportunities for improvement were identified:

- Adjustable difficulty: Introduce different hoop movement speeds to accommodate varying player skill levels (future improvement).
- Scoring reliability: Improve sensor-based detection to reduce missed detections (implemented).
- Audio feedback: Play a sound whenever a successful basket is registered (implemented).
- Competitive gameplay: Introduce a leaderboard to encourage competition and repeated gameplay (implemented).
- Ball retrieval: Improve the physical enclosure to allow players to retrieve basketballs more efficiently (implemented).
- Replayability: Provide additional gameplay modes and customizable round durations (future improvement).


### 11.7 User Testing Video

https://drive.google.com/file/d/19JK6R4gcbY46r-IaZLZ7qA-PFc_S7LjN/view?usp=sharing



## 12. Replication Guide and Project Files

### Hardware Assembly

1. Cut the enclosure panels, then mount the guide, rack, pinion, hoop, and backboard. Check carriage travel and gear engagement by hand. [§7.1–7.4 Mechanical design and fabrication](#7-mechanical-design-and-fabrication)
2. With power off, wire the APDS-9960 and servo pHAT, connect the 128 × 32 OLED to the pHAT’s Qwiic port, and mount the sensor near the net in the ball’s path. Leave cable slack for hoop travel. [§8.3 Proximity sensor](#83-proximity-sensor-scoring) · [§8.5 Wiring and power](#85-wiring-and-power)
3. Check the loaded servo travel before running a round. Start with the hoop empty for sensor calibration, then test made baskets and near misses. [§8.1 Servo control](#81-servo-motor-control) · [§10 Technical testing](#10-technical-testing)

### Install and Run

Enable I²C on the Pi. From the repository root, run the following with Python 3.11.

```bash
cd 'Final Project'
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python arcade_web.py --host 0.0.0.0 --browser-audio
```

Open `http://<pi-ip>:8000` on a laptop on the same network. The laptop plays the game sounds, and hardware mode enables the 128 × 32 OLED by default.

- **Demo** — Run `python arcade_web.py --demo --browser-audio` and use **Simulate basket**. Add `--oled 0.91` to test the display in demo mode.
- **Leaderboard reset** — Stop the server and rename `arcade.sqlite3` (or `arcade-demo.sqlite3` for demo mode). Restart to create a fresh leaderboard.

### Project Files

- [Game server](arcade_web.py) · [Browser interface and sounds](web/) · [Dependencies](requirements.txt)
- [Proximity detector](proxsensor.py) · [Servo control](arcade_motor.py) · [OLED driver](arcade_oled.py) · [Camera prototype](camera_score_new.py)
- [§4 Design sketches and iterations](#4-design-process-and-iterations) · [§1 Gameplay demo](#1-project-overview) · [§12.3 Participant results](#123-participant-results)

## 13. Reflection

### Lessons Learned So Far

One of our biggest lessons was that designing individual components is very different from making them work together as a complete system. For example, our initial circular sliding rail seemed reasonable in CAD, but once we attached the backboard and hoop, their weight caused the carriage to tilt and affected the gear alignment. This taught us the importance of considering weight distribution, mechanical stability, and real-world constraints early in the design process.

We also learned the value of iterative prototyping and simplifying our designs. Our initial carriage had several supporting components that added unnecessary weight and complexity. Through multiple iterations, we developed a simpler integrated rack-and-carriage design that was easier to assemble and more stable.

Another important lesson was that a technically feasible solution is not always the most practical one. We initially spent considerable time developing a camera-based scoring algorithm, but limitations in frame rate, lighting, and object tracking made it difficult to achieve consistent detection. Switching to a proximity sensor provided a simpler approach that was better suited to our project.

Finally, integrating hardware and software introduced unexpected challenges. For example, audio playback through the Raspberry Pi speaker was unreliable, so we eventually moved sound playback to the browser. We learned that testing individual components independently before integrating them helped us identify and solve problems more efficiently.

### What We Would Do Differently

If we were to start the project again, we would build and test a functional mechanical prototype earlier, including the full weight of the hoop and backboard. This would have helped us identify the stability and alignment problems sooner, before spending time refining designs that were eventually replaced. We would also evaluate different scoring approaches earlier rather than investing so much time in computer vision. Testing a basic camera solution alongside a proximity sensor from the beginning would have helped us compare their feasibility and reliability. 

Another improvement would be to integrate the hardware and software progressively throughout development, rather than focusing heavily on individual components before testing them together. We would also document more quantitative results, such as scoring accuracy, repeated motor movement cycles, and detection failures, to better evaluate our design decisions.

### Future Improvements

Potential extensions include adjustable hoop speeds, multiple difficulty levels, improved scoring robustness, and additional visual or audio feedback. These are possible future features, not claims about the current system.

The highest priorities from the technical checks are measuring loaded travel, validating shot accuracy at several hoop positions, and running a complete physical round with outside participants. Those results can guide decisions about hoop speed controls, difficulty levels, and measuring how consistently the hoop moves during a round.

## 14. Team Contributions

Alex Yen worked on the arcade enclosure design and lasercut, while David was in charge of the 3D prints and designs on TinkerCAD. We both collaborated together to decide about final components dimensions and overall project structure. We also worked together on calibrating the proximity sensor, developing the web app and coding the servo motor moving mechanism.

## 15. References and Acknowledgments

- [Developing and Designing Interactive Devices](https://github.com/FAR-Lab/Developing-and-Designing-Interactive-Devices) and the [final project brief](../FinalProject.md).
- [SparkFun proximity sensor breakout](https://www.sparkfun.com/products/15177) and [Pi Servo pHAT hookup guide](https://learn.sparkfun.com/tutorials/pi-servo-phat-v2-hookup-guide).
- [Adafruit APDS-9960 breakout guide](https://learn.adafruit.com/adafruit-apds9960-breakout?view=all).
- [OpenCV HSV thresholding tutorial](https://docs.opencv.org/4.x/da/d97/tutorial_threshold_inRange.html), [Picamera2](https://github.com/raspberrypi/picamera2), and [Eclipse Paho MQTT for Python](https://eclipse.dev/paho/index.php?page=clients/python/index.php).
- [Autodesk Fusion sketch export documentation](https://help.autodesk.com/view/fusion360/ENU/?caas=caas%2Fsfdcarticles%2Fsfdcarticles%2FHow-to-Save-Sketch-as-DXF-in-Fusion-360.html) and [Fusion mesh export documentation](https://help.autodesk.com/view/fusion360/ENU/?caas=caas%2Fsfdcarticles%2Fsfdcarticles%2FHow-to-export-an-STL-file-from-Fusion-360.html).

AI assistance was used to implement and verify the browser scoreboard and to draft this README headers from project records. The concept section references the archived sketches and CAD studies.