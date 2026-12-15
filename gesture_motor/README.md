<h1 align="center">Gesture Motor</h1>

<p align="center">
  <b>Show fingers to a webcam and a DC motor spins at a matching speed. MediaPipe counts the fingers on a laptop and sends the count over WiFi (UDP) to an ESP32, which drives the motor.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/ESP32-Arduino-E7352C?style=flat-square&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
</p>

<p align="center">
  <a href="https://github.com/kk-Dollar/robomanthan_assignment"><b>Source code →</b></a>
</p>

---

## Demo

<p align="center">
  <a href="media/gesture_motor_demo.mp4">
    <img src="media/gesture_motor_preview.gif" width="520" alt="Finger count controlling motor speed" />
  </a>
  <br/>
  <sub>▶ Click the preview for the full video (real hardware, 33 s). The phone recording of the motor is in the top-right corner.</sub>
</p>

| Fingers | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Motor speed | 0% | 40% | 50% | 60% | 80% | 100% |

## How it works

```
webcam → MediaPipe Hands → count fingers → debounce → UDP ──WiFi──► ESP32 → PWM → TB6612FNG → motor
                                                                     │
                                                  no packet for 500 ms → stop
```

1. **Vision:** MediaPipe finds 21 hand landmarks. A finger is up when its tip is above its middle joint; the thumb is checked sideways, depending on left or right hand.
2. **Debounce:** a new count is used only after it stays the same for 5 frames, so the motor doesn't jerk.
3. **Link:** the count is sent over UDP every frame. A lost packet doesn't matter because a fresh one comes about 33 ms later, and there's no TCP retransmission delay.
4. **ESP32:** accepts only `0` to `5`, sets 20 kHz PWM on a TB6612FNG driver, and **stops the motor if no packet arrives for 500 ms**, for example if the laptop program crashes or WiFi drops.

## Problems solved along the way

- **The motor wouldn't start below 40% PWM.** A PWM sweep showed this, so 1 finger starts at 40%.
- **Dropped UDP packets:** caused by the ESP32's WiFi power saving. Fixed with `WiFi.setSleep(false)`.
- **ESP32 brownout resets** when the motor and ESP32 shared a 5 V buck converter. Fixed with separate supplies and a common ground.

## Stack

| Layer | Tools |
|---|---|
| Vision | Python, OpenCV, MediaPipe Hands |
| Comms | WiFi, UDP |
| Firmware | ESP32 (Arduino / PlatformIO), C++, LEDC PWM |
| Hardware | ESP32-WROOM-32, TB6612FNG, DC motor, buck converter |

---

<p align="center">
  <a href="../README.md">← All project demos</a>
</p>
