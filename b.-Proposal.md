# Background & Necessity

 The foot is the body part that has the most bones in the human body and absorbs as much as 16 tons of force while walking 1km.

By observing these foot conditions closely, we can also infer human disease relationships. Diseases usually associated with foot and gait include fractures, dislocations, foot fasciitis, epidermis, and lower body imbalance. Most of them are acquired diseases that cannot be easily identified with the naked eye unless accompanied by pain

![image](https://user-images.githubusercontent.com/83687471/172042223-cc76f95f-bdf2-49a1-9284-594a16a3ea87.png)

It is known that about 20% of spinal and joint diseases are caused by wrong gait.

Illnesses related to wrong walking are increasing every year.

We looked at the apps that are already on the market.

Most of them were apps that measured and recorded simple steps and exercise records, such as Samsung Health and Pacer, and there were no apps that judged the walk and corrected it in the right posture.

So We thought our project was competitive enough.

![image](https://user-images.githubusercontent.com/83687471/172042231-018f62d1-2e38-4395-9e91-0e87524282f1.png)

Depending on the shape of the gait, the joint movement pattern, force, kinetic energy and positional energy during one cycle, and the surface that touches the ground will vary.

Prevent these diseases if users can correct their gait through wearable devices

Several products have been released due to this need. But they are underutilized and performing poorly. So We decided to make a product that is superior to the existing products and focuses on posture correction.

# Circuit of modules

![image](https://user-images.githubusercontent.com/83687471/172042240-456d9801-d2de-43a0-b9ba-1886927f35d5.png)

Bluetooth Serial Module

- Communication with smartphone

Lithium Polymer Battery

- Supply power to Arduino

Force Sensitive Resistor

- Measure the pressure on the soles of the feet.

Boost converter

- Boosts the voltage and charges the battery.

Accelerometer and Gyro Module

- Detects the angle of rotation

Arduino Nano, 4 pressure sensors and 1 gyro sensor are attached to the shoe to collect data on the user's walking

A project that analyzes data collected in conjunction with a smartphone app with Bluetooth Low Energy, measures and feedbacks the current user's posture

# the standard of correct walking : Correct answer data

1. Foot progression angle

![image](https://user-images.githubusercontent.com/83687471/172042249-2dc0d4d3-5f60-4331-9ac7-ca965e76dbc4.png)

2. Plantar pressure patterns

![image](https://user-images.githubusercontent.com/83687471/172042253-a040ecc0-9a2b-478d-915b-5b21f77738e1.png)

Red : higher pressures than normal gait

Bule : lower pressures than normal gait

(A) : In-toeing gait

(B) : Out-toeing gait

3. Order of Pressure

Normal gait cycle : Rearfoot -> Midfoot -> Forefoot

# Footwear Data

## 1. **Gyro Sensor**
![image](https://user-images.githubusercontent.com/83687471/172060536-936dd799-51bf-4b32-b1f5-97d03ab7251c.png)


Θ = AX / AY

The wrong posture according to the angle of the foot can be classified according to the table above, that is, the angle of the foot

## 2. **Force Sensitive Resistor**

Pressure sensors will be installed in the four areas marked on the right foot to determine the footprint pressure pattern and pressure order.

### The number of steps
![image](https://user-images.githubusercontent.com/83687471/172060547-0b354e85-1cc4-4a48-b4d9-144b9d20dd1a.png)


Data from the pressure sensor, which has the largest change among several pressure sensors, can be converted into frequency-type data through FFT, and the number of steps per second can be obtained by dividing the total number of samples by the number of steps per second. Divide the entire sample by the number of samples per step to make a group, and obtain P_norm by normalizing each group.

If P_norm < P_up  is fall off the ground express to 0,

If P_norm > P_down is feet touch the ground express to 1

⇒ Whenever number change from 0 to 1 is judged by one step

### Determining the Correct Posture Additionally

![image](https://user-images.githubusercontent.com/83687471/172060558-5dee03ef-fb12-4532-96a2-a16a7ddb071d.png)


It is going to increase accuracy by using pressure sensors based on the inner and outer steps divided by gyro sensors.

First, the wrong gait is determined by the gyro sensor.

After that, the strength of the wrong gait is determined by using the pressure sensor. In the case of the saddle gait, the front part of the foot goes inward, so the pressure sensor 3 in the inner part is smaller than the pressure sensor 2 in the outer part of the foot ball. At this time, the degree of saddle walking may be measured through the pressure difference ratio.

On the other hand, since the inner part of the foot faces the traveling direction, the value of the pressure sensor 2 at the outer part is smaller than the value of the pressure sensor 3 at the inner part of the foot ball in the traveling direction. At this time, it is possible to measure the degree of eight steps through the difference ratio of pressure.

In the case of normal walking, the progression of the foot can be determined by comparing the degree of sensors 2 and 3 in the middle of the heel-middle-front pressure.

# Application

- The number of steps and the results of the judgment on how to walk
- Displays the percentage of correct and incorrect walking for the gait
- Feedback on incorrect proportions

# Flow

![image](https://user-images.githubusercontent.com/83687471/172060566-4ba6d1a2-67a2-461d-843f-c3ca51bc5470.png)


# Expected effect

- Prevention of diseases that can be caused by wrong gait
- Can analyze postures that are not easily distinguished by the naked eye
- Real-time correct posture can be corrected in daily life with walking feedback function
- Consumed calorie analysis and pedometer capabilities enable user health care
- Leaping on the Growing Digital Health Industry

# Timeline

**7/1 ~ 8/31**
* Hardware
* Data Collection

**9/1 ~ 10/15**
* Data Analysis

**10/16 ~ 11/1**
* Data visualization	

**11/2 ~ 11/16**
* Prototype

**11/17 ~**
* Testing