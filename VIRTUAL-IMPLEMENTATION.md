
# VIRTUAL IMPLEMENTATION
## BILLING CHART
| S.NO |  COMPONENTS | DESCRIPTION | MATERIALS OF WHICH COMPONENTS ARE MADE | QUANTITY |
|-----|-------------------|----------------|-------------|-----|
|1.| MAIN BODY | 10 mm density| FOAM SHEET | 2 |  
|2.| WHEELS | DC MOTOR WHEELS 8 CM DIAMETER | RUBBER/HARDEN PLASTIC | 4 | 
|3.| DC MOTOR | 30 RPM DC MOTOR | - | 4 |  
|4.| SERVO MOTOR | SG 90 TOWER PRO MICRO SERVO MOTOR | - | 2 | 
|5.| ARDUINO BOARD | ARDUINO MEGA 2560 | - | 1 | 
|6.| BREAD BOARD | | | 1 | 
|7.| PLATFORM | 3 mm density | ACRYLIC SHEETS | 3 |  
|8.| GYRO ACCELEROMETER  MOUDULE | MPU6050 TRIPLE AXIS MODULE |  | 
|9.| JUMPER WIRES | MALE TO FEMALE | | 40 | 
|10.| IR SENSOR|IR INFRARED OBSTACLE AVOIDANCE SENSOR MODULE||1|

## ELECTRONIC CIRCUIT DIAGRAMS OF SUB SYSTEMS

### BALANCING UNIT

![circuit 1 b](https://user-images.githubusercontent.com/60064592/74802691-9b5ead00-5300-11ea-9463-17e54c27b32a.png)

### OBSTACLE DETECTING UNIT

![circuit 2 oi](https://user-images.githubusercontent.com/60064592/74802913-3a83a480-5301-11ea-969d-d250e2da0a92.png)

### MOVEMENT UNIT

![2](https://user-images.githubusercontent.com/59829289/75844774-180f8200-5dfd-11ea-8391-3df497a1a3c3.png)

### FINAL CIRCUIT

![1](https://user-images.githubusercontent.com/59829289/75844517-480a5580-5dfc-11ea-91d1-58cb2e809dbd.png)

## FLOW CHART OF SUB SYSTEMS

### BALANCING UNIT

![2](https://user-images.githubusercontent.com/60023380/76384156-2cff8e80-6384-11ea-908b-ac7b34baae24.png)

### MOVEMENT UNIT

![1](https://user-images.githubusercontent.com/60023380/75845921-9f122980-5e00-11ea-9397-c062adf60e9d.png)

### OBSTACLE DETECTING UNIT

![Untitled](https://user-images.githubusercontent.com/60023380/75667682-12e7f100-5c9e-11ea-924a-14d2dd564ec3.png)

## 3D MODEL OF SUB SYSTEMS

### BALANCING UNIT

![4](https://user-images.githubusercontent.com/59829289/79142182-b74e6e80-7dd8-11ea-8695-51f116b6badd.png) 
![1 3](https://user-images.githubusercontent.com/59829289/76390441-68558980-6393-11ea-85b2-f06e19f5ad8b.png) 

### CHASSI

 ![1 2](https://user-images.githubusercontent.com/59829289/76390425-61c71200-6393-11ea-9b4f-c9e4f95e02a7.png)  
### MOTORS
 ![1 5](https://user-images.githubusercontent.com/59829289/76390381-507e0580-6393-11ea-9f02-5186d82e3d2f.png)   
![1 4](https://user-images.githubusercontent.com/59829289/76390531-98049180-6393-11ea-8278-84e5906d4628.png)
### NUT AND BOLT
![1 6](https://user-images.githubusercontent.com/59829289/76390350-452ada00-6393-11ea-8bda-3eb6feab7a29.png)  
 ![1 8](https://user-images.githubusercontent.com/59829289/76390464-73101e80-6393-11ea-9ea6-252eefa05dff.png)
### PLATFORM
![3](https://user-images.githubusercontent.com/59829289/79142187-bb7a8c00-7dd8-11ea-898f-4415db4119a1.png) 

### MOVEMENT UNIT
![1 1](https://user-images.githubusercontent.com/59829289/76390402-596ed700-6393-11ea-8433-59036a8fe9fb.png) 

![Screenshot (138)](https://user-images.githubusercontent.com/59829289/79142197-c03f4000-7dd8-11ea-811f-faed0e725cbd.png)

### FINAL UNIT

![4](https://user-images.githubusercontent.com/60023380/76384438-da72a200-6384-11ea-9146-36c4bfdb7475.jpeg)

## DATA SHEET

MPU6050 - Accelerometer and Gyroscope Module

![](https://components101.com/sites/default/files/component_pin/MPU6050-Pinout.png)

MPU6050 Features
* MEMS 3-aixs accelerometer and 3-axis gyroscope values combined
* Power Supply: 3-5V
* Communication : I2C protocol
* Built-in 16-bit ADC provides high accuracy
* Built-in DMP provides high computational power
* Can be used to interface with other IIC devices like magnetometer
* Configurable IIC Address
* In-built Temperature sensor

### Where to Use MPU6050

The MPU6050 is a Micro Electro-Mechanical Systems (MEMS) which consists of a 3-axis Accelerometer and 3-axis Gyroscope inside it. This helps us to measure acceleration, velocity, orientation, displacement and many other motion related parameter of a system or object. This module also has a (DMP) Digital Motion Processor inside it which is powerful enough to perform complex calculation and thus free up the work for Microcontroller.

The module also have two auxiliary pins which can be used to interface external IIC modules like an magnetometer, however it is optional. Since the IIC address of the module is configurable more than one MPU6050 sensor can be interfaced to a Microcontroller using the AD0 pin. This module also has well documented and revised libraries available hence it’s very easy to use with famous platforms like Arduino. So if you are looking for a sensor to control motion for your RC Car, Drone, Self balancing Robot, Humanoid, Biped or something like that then this sensor might be the right choice for you.

### TowerPro SG90 Servo

Specifications

Modulation: Analog

Torque:	4.8V: 25.00 oz-in (1.80 kg-cm)

Speed:	4.8V: 0.12 sec/60°

Weight:	0.32 oz (9.0 g)

Dimensions:Length:0.91 in (23.0 mm)

Width:0.48 in (12.2 mm)


Height:1.14 in (29.0 mm)

Motor Type:3-pole

Gear Type:Plastic

Rotation/Support:Bushing

Pulse Width:500-2400 µs

### IR Sensor:
Infrared Obstacle Sensor Module has builtin IR transmitter and IR receiver that sends out IR energy and looks for reflected IR energy to detect the presence of any obstacle in front of the sensor module. The module has on board potentiometer that lets the user adjust the detection range. The sensor has a very good and stable response even in ambient light or in complete darkness.

Specifications:

Operating Voltage: 3.0V – 5.0V

Detection range: 2cm – 30cm (Adjustable using potentiometer)

Current Consumption:at 3.3V : ~23 mA,at 5.0V: ~43 mA

Active output level: Outputs Low logic level when obstacle is detected
on board Obstacle Detection LED indicator


![SERVO1](https://user-images.githubusercontent.com/60073394/75845015-d6330b80-5dfd-11ea-80e6-07ed34967db4.png)


