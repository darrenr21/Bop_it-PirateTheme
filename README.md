Embedded Bop-It Game
ECE 1895 Junior Design — University of Pittsburgh

Author: Darren Ravichandra

Overview
This is a Bop-It style reaction game built on an ATmega328P microcontroller. The game picks a random command, plays an audio cue through a DFPlayer Mini, and gives you a shrinking time window to respond with the right input. Get it right and the game speeds up. Get it wrong or run out of time and it is game over.

How It Works
The whole game runs on a finite state machine with 5 states: IDLE, NEW_ROUND, WAIT_INPUT, FEEDBACK, and GAME_OVER. Each state handles a specific part of the game loop and transitions cleanly into the next one based on player input or timing.
The three inputs are a push button, a toggle switch, and a potentiometer. Each round the game randomly picks one of three commands: Slash (button), Fire (switch), or Steer (potentiometer). Audio cues are played over the DFPlayer Mini to tell the player what to do. Input detection uses edge detection on the button and switch so it registers a single action rather than a hold. The potentiometer uses a threshold based delta from a per-round baseline to filter out noise.
Difficulty scales automatically. The time window starts at 4.5 seconds and shrinks linearly down to 1.3 seconds as the score climbs toward 40, then stays there. The game ends at a score of 99 with a win condition.
The score is displayed on two multiplexed 7-segment displays driven through BCD decoders, showing values from 0 to 99.

Hardware

ATmega328P (Arduino Uno)
DFPlayer Mini audio module
Push button
Toggle switch
Potentiometer
Two 7-segment displays with BCD decoders
Speaker


File Structure
├── bop_it.ino    # main game logic, state machine, input handling, audio, display

How to Run
Requirements

Arduino IDE
DFRobotDFPlayerMini library (install via Arduino Library Manager)
SD card loaded with audio files named 0001.mp3 through 0008.mp3

Audio File Order
0001.mp3 — Slash command
0002.mp3 — Steer command
0003.mp3 — Fire command
0004.mp3 — Wrong answer
0005.mp3 — Correct answer
0006.mp3 — Background music (looped)
0007.mp3 — Win sound
0008.mp3 — Lose sound
Setup

Load audio files onto the SD card in the DFPlayer Mini
Wire up hardware according to the pin definitions at the top of the sketch
Flash bop_it.ino to the Arduino
Press the button to start


Technical Highlights

Finite state machine for clean game loop management
UART communication with DFPlayer Mini via SoftwareSerial at 9600 baud
Edge detection on button and switch inputs to register single actions
Potentiometer with per-round baseline reset and threshold filtering
Linear interpolation for progressive difficulty scaling
BCD decoder driven 7-segment display showing scores up to 99
Analog pin used as randomness seed for varied gameplay each run
