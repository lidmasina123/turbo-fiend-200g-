
# Turbo Fiend 200g

**Turbo Fiend 200g** is a 200 g combat robot inspired by the 3 lb world champion Turbo Fiend. The design aims to challenge the current 200 g meta, which is dominated by conventional 2WD drum bots.

Instead of building another standard drum bot, I wanted to explore a different approach. After researching successful combat robots, I came across Turbo Fiend and was particularly interested in its combination of a wide drivetrain, a small high-speed spinning weapon and long TPU forks.

This combination allows the robot to control engagements, get underneath opponents and maintain good driving performance.

My goal is to adapt these design principles to the 200 g weight class, creating a compact robot capable of competing against the current meta.
<img width="615" height="352" alt="image" src="https://github.com/user-attachments/assets/8c4c6616-0c83-438e-91af-fbcaf1dde381" />
<img width="724" height="553" alt="image" src="https://github.com/user-attachments/assets/544b38a3-da43-4229-85a3-053af5f79a54" />
<img width="599" height="234" alt="image" src="https://github.com/user-attachments/assets/54ed459c-7dba-46af-9b58-93154c580f84" />

<img width="848" height="714" alt="Ekrānuzņēmums 2026-12-19 215632" src="https://github.com/user-attachments/assets/bb045d81-55fb-45fd-b729-893185544d08" />

---

# Features

## 1. Wide 2WD Drivetrain

The robot uses two independently driven brushless planetary gearmotors. The wide drivetrain provides a stable platform and helps with positioning during fights.

## 2. High-Speed Single-Tooth Weapon

Instead of a large drum or eggbeater, Turbo Fiend 200g uses a compact single-tooth spinning disk.

The smaller weapon allows more weight to be allocated to the drivetrain and chassis while maintaining the ability to deliver powerful impacts.

The weapon is driven by a T-Motor VELOX V2306 V3 2550KV brushless motor.

## 3. Long TPU Forks

The front forks are designed to get underneath opponents and improve engagement control.

They are planned to be made from flexible TPU to provide impact resistance and reduce the chance of breaking during fights.

## 4. Lightweight Chassis

The chassis combines 3D-printed components with a 1 mm carbon-fibre top plate.

The design aims to keep the robot lightweight while protecting the internal components.



## 5. Motor Protection

Custom PA12 motor guards protect the exposed motor output areas and prevent wires from rubbing against rotating components.

---

# Mechanical Design

## Chassis

The chassis is designed around the placement of the drivetrain, weapon system and electronics.

The floor has been mirrored to create symmetrical mounting positions and includes an internal channel for routing wires through the centre of the robot.

The design also includes additional fillets and chamfers to improve geometry and remove unnecessary sharp edges.

## Drive System

- 2 × Repeat Robotics Mini 16 mm brushless planetary gearmotors
- 25 mm wheels

## Weapon System

The weapon uses a balanced single-tooth disk driven by a T-Motor VELOX V2306 V3 2550KV brushless motor.

The motor was selected because of its 4 mm titanium shaft, which offers improved durability compared with smaller motor shafts.

## Forks

The front forks are designed to improve the robot's ability to get underneath opponents.

Their geometry has been refined to make the leading edges thinner and improve engagement against low-profile opponents.

The planned material is TPU, although PA12 is also being considered.

## Top Plate

The top plate is designed to be manufactured from 1 mm carbon fibre.

It is attached to the chassis using 2.3 mm wood screws.

---

# Wierind diagram 

<img width="1034" height="1026" alt="image" src="https://github.com/user-attachments/assets/81d4e771-7c7a-4263-9289-9e6ef0789806" />


| Component | Model |
|---|---|
| Drive ESC | AM32 Dual Brushless Drive ESC |
| Drive motors | 2 × Repeat Robotics Mini 16 mm Brushless Planetary Motor MK4 |
| Weapon ESC | AM32 Micro Drive ESC |
| Weapon motor | T-Motor VELOX V2306 V3 2550KV |
| Receiver | BetaFPV ELRS Lite 2.4GHz |
| Transmitter | RadioMaster Pocket Crush ELRS |

## Radio Control

The robot uses ExpressLRS 2.4GHz for radio communication.

The BetaFPV ELRS Lite receiver connects to the control system and receives commands from the RadioMaster Pocket Crush transmitter.

---

# Bill of Materials

| Part | Link | Price (€) | Qty | Total (€) |
|---|---|---:|---:|---:|
| AM32 Dual Brushless Drive ESC | [SoBotz](https://sobotz.com/en/product/am32-dual-brushless-drive-esc/) | 51.00 | 1 | 51.00 |
| Repeat Robotics Mini 16mm Brushless Planetary Motor MK4 | [Palm Beach Bots](https://palmbeachbots.com/products/repeat-robotics-mini-16mm-brushless-planetary-motor-mk4-3mm-shaft) | 33.95 | 2 | 67.90 |
| BetaFPV ELRS Lite Receiver | [Brick Racing](https://shop.brickracing.com/Radios/Receivers-RX/BetaFPV-ELRS-Lite-Receiver-Flat-Antenna-2-4G) | 16.90 | 1 | 16.90 |
| T-Motor VELOX V2306 V3 2550KV | [Brick Racing](https://shop.brickracing.com/motors/Motors-combos/T-Motor-VELOX-V2306-V3-2550KV-Motor) | 15.90 | 1 | 15.90 |
| AM32 Micro Drive ESC | [SoBotz](https://sobotz.com/en/product/am32-micro-drive-esc/) | 24.00 | 1 | 24.00 |
| Brick Racing Shipping | — | 2.48 | 1 | 2.48 |
| SoBotz Shipping | — | 6.59 | 1 | 6.59 |
| RadioMaster Pocket Crush ELRS | [Brick Racing](https://shop.brickracing.com/Radios/Radio-Transmitters-TX/Radiomaster-Pocket-Crush-ELRS-2-4G-Remote) | 76.90 | 1 | 76.90 |

## Total Cost

**€261.67**


# Manufacturing

The robot uses a combination of 3D printing and carbon-fibre fabrication.

| Material | Estimated requirement | Application |
|---|---:|---|
| 3D-printing filament | 80 g | Printed components |
| Carbon fibre | 20 × 10cm sheet | 1 mm top plate |
| TPU | 60g | Forks and flexible motor supports |
| PA12 | 10g | Motor guards |




# Assembly

The robot is designed with modular components to make manufacturing, assembly and maintenance easier.

## Step 1 – Prepare the Chassis

3D-print the chassis components and manufacture the carbon-fibre top plate.

Check that all mounting holes and component interfaces align correctly.

## Step 2 – Install the Drive Motors

Mount both Repeat Robotics brushless planetary gearmotors using M2 screws.

Install the wheels and check that both sides rotate freely.

## Step 3 – Install the Motor Guards

Install the custom PA12 motor guards.

Make sure the guards prevent wires from contacting the rotating motor outputs.

## Step 4 – Install the Weapon Motor

Mount the T-Motor VELOX V2306 V3 2550KV motor in its dedicated mounting position.

Install the weapon disk and verify that it is properly balanced and has sufficient clearance.

## Step 5 – Install the Forks

Attach the TPU forks to the front of the chassis.

Check their alignment and ground clearance.

## Step 6 – Install the Electronics

Mount the AM32 Dual Brushless Drive ESC, weapon ESC and ELRS receiver.

Route the wiring through the central electronics channel.

## Step 7 – Connect the Electronics

Connect the battery, ESCs, motors and receiver according to the wiring diagram.

Configure the ESCs and verify motor directions.

## Step 8 – Finish Assembly

Install the carbon-fibre top plate using 2.3 mm wood screws.

Secure the battery and check that all components are properly mounted.

## Step 9 – Testing

Test the drivetrain, weapon system and radio control independently.

Verify the failsafe, motor directions and weapon operation before any combat testing.




