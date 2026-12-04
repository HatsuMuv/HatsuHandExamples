# 3D Model Files for HatsuHand

Welcome to the **3D Model Files** folder for **HatsuHand** users! Here, you will find essential STEP files designed to enhance your experience with HatsuHand, offering flexibility in customization and integration. These files are provided to assist in the attachment, modification, and sensor integration for HatsuHand.

## Contents

- ### **Mount Connector.step**
  The **Mount Connector** is the core part to securely connect HatsuHand to your custom wrist or robotic arm. This model provides the required interface for stable and adjustable mounting.

- ### **Finger Tips**
  Each finger tip model is provided to enable customization. These can be modified to embed sensors or adapt to specific application needs.

  - **IndexFingerTip.step**
  - **MiddleFingerTip.step**
  - **RingFingerTip.step**
  - **PinkyFingerTip.step**
  - **ThumbFingerTip.step**

- ### **Adapters**
  Adapters for different robot arm or motors

  - **AdapterForUR5e.step** : An adapter for connecting to UR5e robot arm

- ### **Sensor Mounted Finger Tips**
  Finger tip fits for sensors that you can purchase from market

  - **General fingerTip_MMS101_sensor.STEP** : A finger tip designed for fit a **6-axis force torque sensor MMS101** made by **MinebeaMitsumi**. [EN Site](https://product.minebeamitsumi.com/en/product/category/sensor/6-axis_force_torque/parts/MMS101.html) / [JP Site](https://pr.minebeamitsumi.com/6axisforce/?utm_source=productsite&utm_medium=banner&utm_campaign=gatharing_2308&_gl=1*x0zkf2*_gcl_au*MTI1MDg4Mzk0Mi4xNzQzMjE4NTAz*_ga*NzEwMjgwOTA5LjE3NDMyMTg1MDM.*_ga_9R3KCTGKRS*MTc0MzIxODUwMi4xLjAuMTc0MzIxODUwMi4wLjAuMA..)

## Mounting the MMS101

Use the same screw specification for both joints: the printed fingertip to the MMS101, and the MMS101 to the HatsuHand finger-side mount.

| Item | Specification |
| --- | --- |
| Thread | M1.6 × 0.35 mm |
| Screw length (under the head) | 3.5 mm |
| Head | Low-profile pan head, diameter ≤ 2.5 mm and height ≤ 0.5 mm |
| Example | [WILCO U-1635-01](https://wilco.jp/products/U/U--1.html), with a 2.3 mm head diameter and 0.5 mm head height |

Use clearance holes in the printed resin parts. The screws thread into the MMS101, not into the resin; no tapping or threaded inserts are needed in the printed parts.

The [MMS101 datasheet (mechanical drawings)](https://pr.minebeamitsumi.com/6axisforce/download/datasheet_en.pdf#page=34) specifies a maximum screw engagement of **1.8 mm**, measured from the sensor's mounting surface. In the sample assembly, a 3.5 mm screw through a 2.0 mm mounting section engages approximately 1.5 mm of thread. Measure the actual thickness from the screw head's seating surface to the sensor face on each printed part. Do not substitute a 4.0 mm screw for the 2.0 mm section: it would engage approximately 2.0 mm and exceed the limit.
