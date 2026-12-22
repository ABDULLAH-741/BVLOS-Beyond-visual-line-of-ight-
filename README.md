# BVLOS Flight-Assistance HUD for an RC Aircraft
 
A prototype that shows the pilot an artificial horizon inside FPV goggles, so the aircraft’s attitude can be read from instruments as well as by eye.
 
**Internship project** at Tamil Workshop, June–July 2025
 
> The PCB and 3D source files are confidential, so they are not included.
 
## How it works
- An onboard unit reads motion sensors and calculates the aircraft’s orientation.
- A 433 MHz telemetry radio sends the data to the ground.
- A small OLED in the goggles shows the horizon, pitch/roll bars and alerts.
- A separate RC transmitter is used for manual control.
 
## My role
- Designed 3D parts, housings and component mounts in FreeCAD
- Developed PCB layouts in KiCad for power and sensor interfaces
- Helped select the MCU, display, telemetry module and battery
 
## Tools and parts
- **Design:** KiCad, FreeCAD
- **Firmware:** Arduino IDE (C/C++)
- **Hardware:** ESP32-C3, IMU sensors over I²C, 3DR 433 MHz telemetry, 0.96″ OLED, fixed-wing airframe
 
## Challenges and solutions
| Challenge | Solution |
|---|---|
| I used FreeCAD while the team used SolidWorks | Shared all designs as STEP files |
| Shaping the curved, head-fitting housing | Traced FPV goggle curvature with Bezier curves |
 
Other challenges included MCU selection, display driver problems, weight and power limits, and the aircraft’s center of gravity.
 
## Results
- Flight-tested with real-time horizon display and no noticeable lag
- Telemetry link tested to about 300 m (design target: about 2 km, not yet validated)
 
## Limitations and next steps
- Improve OLED visibility in sunlight
- Reduce the need for sensor recalibration
- Add GPS and heading stabilization
- Test the longer range, within local flying rules
 
## 3D design
### First prototype
![First prototype of the headset design](Design/3d/2.Firstprototype.png)
 
### Final prototype
![Final prototype of the headset design](Design/3d/3.Finalprototype.png)
 
## Electronics and build
| Board testing | Electronics in the housing |
|---|---|
| ![Hand-held board with a lit indicator](Design/PCB/BVLOS1.jpg) | ![Boards and wiring mounted in the red housing](Design/PCB/BVLOS2.jpg) |
| **OLED display test** | **Parts during assembly** |
| ![Lit OLED display](Design/PCB/BVLOS3.jpg) | ![Printed parts and electronics on the workbench](Design/PCB/BVLOS4.jpg) |
 
### Prototype development
![3D-printed parts with mounted electronics](Design/PCB/Prototype1.png)
 
