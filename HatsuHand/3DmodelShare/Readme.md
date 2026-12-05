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

  - [**General fingerTip_MMS101_sensor.STEP**](General%20fingerTip_MMS101_sensor.STEP): A fingertip for the MinebeaMitsumi MMS101 six-axis force/torque sensor. [English product page](https://product.minebeamitsumi.com/en/product/category/sensor/6-axis_force_torque/parts/MMS101.html) / [Japanese product page](https://pr.minebeamitsumi.com/6axisforce/)

    #### Mounting the MMS101

    Use **M1.6 × 0.35, 3.5 mm long** low-profile pan-head screws for both joints: fingertip to sensor and sensor to HatsuHand. Choose a head no more than **2.5 mm in diameter** and **0.5 mm high**, such as the [WILCO U-1635-01](https://wilco.jp/products/U/U--1.html) (2.3 mm diameter, 0.5 mm high).

    Use clearance holes in the printed resin. The screws thread into the sensor; the resin does not need threads or inserts.

    A 3.5 mm screw through the sample's 2.0 mm mounting section protrudes about **1.5 mm** into the sensor. Check the actual protrusion with the screw seated in the mounting part. The [MinebeaMitsumi installation precautions](https://pr.minebeamitsumi.com/6axisforce/download/datasheet_en.pdf#page=38) specify a maximum insertion of **1.7 mm** from the sensor's mounting surface on either face. The nominal 1.8 mm tapped-hole depth is not the insertion limit; a longer screw can damage the internal FPC or IC. A 4.0 mm screw through a 2.0 mm section exceeds the limit.
