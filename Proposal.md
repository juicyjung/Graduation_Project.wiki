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