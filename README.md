# Xbox-Driven ESP32 Explorer: a camera-enhanced rover

A 3D-printed RC rover driven by an Xbox Series X controller over Bluetooth, with an onboard ESP32-CAM that streams live video over Wi-Fi to a browser. The chassis, suspension, gearbox and CV joints are mostly printed in PLA and TPU, based on the open-source [Tarmo5](https://www.printables.com/model/348623-3d-printed-rc-car-tarmo5) by Engineering Nonsense. It is rear-wheel drive, with a 930 KV brushless motor through a 50 A ESC, a 20–30 kg servo for steering, and a 3S 11.1 V LiPo.

This was my first independent project, built over about a month in early 2025. It was featured on Instructables: [full six-step build guide](https://www.instructables.com/Xbox-Driven-ESP32-Explorer-a-Camera-Enhanced-Rover/).

<!-- TODO: hero photo of the finished rover -->
<!-- ![The rover](docs/images/rover.jpg) -->

## How it works

```mermaid
flowchart LR
    X["Xbox Series X<br/>controller"] -->|"Bluetooth<br/>(Bluepad32)"| ESP["ESP32 DevKit V1"]
    ESP -->|"PWM 350 Hz, GPIO 18"| SERVO["Steering servo<br/>20–30 kg"]
    ESP -->|"PWM 50 Hz, GPIO 19"| ESC["ESC 50 A"]
    ESC --> MOT["C3542 930 KV motor"] --> GEAR["Pinion → main gear<br/>→ rear wheels"]
    LIPO["3S LiPo 11.1 V"] --> ESC
    ESC -->|"BEC 5 V"| SERVO
    AA["Separate 9 V pack"] --> REG["DC-DC converter<br/>set to 5 V"]
    REG --> ESP
    REG --> CAM["ESP32-CAM<br/>OV2640"]
    CAM -->|"Wi-Fi video"| WEB["Browser"]
```

- **Control.** The ESP32 runs Bluepad32, which pairs with the Xbox controller and reports stick and trigger values.
- **Steering.** The left stick's x-axis (−512 to +512) is mapped to 30–120° on the servo. That's the range the steering linkage allows.
- **Throttle.** The right trigger (0–1023) is mapped to an ESC pulse width (16-bit duty 3277 = stop, 6554 = full throttle at 50 Hz). Pressing the brake, or releasing the throttle, sends the stop value.
- **Video.** The ESP32-CAM runs separately on the same Wi-Fi network and serves the camera feed from Espressif's CameraWebServer example.
- **Power.** The motor and servo run off the LiPo, with the servo powered by the ESC's 5 V BEC. Both ESP boards get their own 5 V supply, so current spikes from the motor can't reset them.

## Design choices

| Decision | Why |
|---|---|
| Tarmo5 printed chassis | A proven open-source RC car design with suspension, CV joints and a gearbox, all printable at home. |
| Modified motor mount | My motor's shaft end is slightly larger than the original Tarmo5 motor's, so I redesigned the mount to fit. |
| Bluepad32 on the ESP32 | Pairs directly with Xbox and other Bluetooth controllers, with no custom remote and no phone app. |
| Separate ESP32-CAM | Keeps video streaming off the control board, so Wi-Fi load can't add lag to steering and throttle. |
| ESP32 Arduino core 2.0.14 | Later versions caused build errors with the ESP32-CAM code. |
| 350 Hz servo PWM | Suits a digital servo and gives faster, smoother steering response than 50 Hz. |
| Separate supply for the electronics | Motor and servo current draw caused voltage dips on the shared LiPo. Isolating the boards fixed resets and ESP32-CAM brownouts. |
| PLA bearing balls in the rear suspension | Metal 6 mm balls weren't available locally. This was a compromise, not a preference (see below). |
| TPU (95A) for bumper, torque dampers and plates | Flexible parts absorb impacts and drivetrain shock. Printed at 230 °C nozzle and 70 °C bed with hairspray for adhesion. |

<!-- TODO: photos — printed parts, wiring, camera enclosure -->
<!-- ![Printed parts](docs/images/parts.jpg) ![Camera enclosure](docs/images/cam-enclosure.jpg) -->

## Findings

| Item | Result |
|---|---|
| Controller pairing | Xbox Series X pairs in a few seconds and live inputs show on serial at 115200 baud |
| Video at 320 × 240 | About 25 fps |
| Video at 1280 × 720 | About 2 fps |
| Face detection on | Frame rate drops at any resolution |
| ESP32-CAM brownouts | Fixed by a 100 µF capacitor across 5 V/GND or a stable 5 V supply |
| PLA bearing balls | Work, but have far more friction than metal and break or fall out under hard acceleration, so they need regular replacing |
| Print settings | 10 % infill, 0.25 mm layers for PLA and TPU on a Creality printer (Creality Print slicer) |

### Limits of these results

- Forward only: there's no reverse in the throttle logic.
- No failsafe: the code doesn't specify what the motor does if the controller disconnects.
- Frame rates are approximate, read off the CameraWebServer page, not measured.
- Top speed, range and battery life were not measured.

## Recommendations

1. Add reverse: set the ESC to forward/reverse mode and map the brake trigger below the neutral pulse.
2. Add a failsafe that sends the stop pulse and centres the steering when the controller disconnects.
3. Replace the PLA bearing balls with metal 6 mm balls, and lubricate the main and pinion gears.
4. Power everything from the LiPo through a proper 5 V buck regulator, so the separate AA pack can go.
5. Show the camera feed and the controller state in one web page.
6. Measure top speed, battery life and video latency.

## Repository layout

<!-- TODO: adjust to match your actual folders -->

| Path | Holds |
|---|---|
| `firmware/rover-control/` | ESP32 sketch: Bluepad32 + servo + ESC |
| `firmware/esp32-cam/` | CameraWebServer configuration for the AI Thinker ESP32-CAM |
| `cad/` | My own parts: modified motor mount, ESP32-CAM enclosure (`esp32-cam-base-version2-top.stl`, `bottom-cam-cover-version3.stl`) |
| `docs/images/` | Photos and figures used in this README |

The Tarmo5 STL files belong to Engineering Nonsense and are not copied here. Download them from [Printables](https://www.printables.com/model/348623-3d-printed-rc-car-tarmo5/files). The full print list (part, material, quantity) and the hardware list (M3/M4 bolts, nuts, threaded rod) are in the [Instructable](https://www.instructables.com/Xbox-Driven-ESP32-Explorer-a-Camera-Enhanced-Rover/).

## Build and flash

In Arduino IDE, add these under **Preferences → Additional Boards Manager URLs**:

```
https://dl.espressif.com/dl/package_esp32_index.json
https://raw.githubusercontent.com/ricardoquesada/esp32-arduino-lib-builder/master/bluepad32_files/package_esp32_bluepad32_index.json
```

Then:

```text
1. Boards Manager → install esp32_bluepad32 (version 2.0.14)
2. Library Manager → install ESP32Servo
3. Rover control:  Board = esp32_bluepad32 → DOIT ESP32 DEVKIT V1
                   open firmware/rover-control/, upload, hold the controller's pair button
4. Camera:         Board = esp32_bluepad32 → AI Thinker ESP32-CAM
                   copy secrets.example.h to secrets.h, add your Wi-Fi details, upload
                   open the IP address shown on the serial monitor in a browser
```

Wiring: servo signal to GPIO 18, ESC signal to GPIO 19, with all grounds shared.

## Credits

Chassis design: [Tarmo5](https://www.printables.com/model/348623-3d-printed-rc-car-tarmo5) by Engineering Nonsense ([assembly videos](https://www.youtube.com/watch?v=cUGfVkaP9bc&list=PLaiGNg1YBwrozUtk9eJII2MJNWrulZJaS)). PLA bearing balls: [Printables model 417455](https://www.printables.com/model/417455-6mm-bearing-ball-tarmo). Controller library: [Bluepad32](https://github.com/ricardoquesada/bluepad32) by Ricardo Quesada.

## Licence

My code and my own CAD parts are released under the MIT licence. See [LICENSE](LICENSE). Tarmo5 parts remain under their original licence.
