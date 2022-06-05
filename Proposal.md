# Background & Necessity

 The foot is the body part that has the most bones in the human body and absorbs as much as 16 tons of force while walking 1km.

By observing these foot conditions closely, we can also infer human disease relationships. Diseases usually associated with foot and gait include fractures, dislocations, foot fasciitis, epidermis, and lower body imbalance. Most of them are acquired diseases that cannot be easily identified with the naked eye unless accompanied by pain

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/336d19a2-bdc9-4f67-863a-f8bb8a9f9286/Untitled.png)

It is known that about 20% of spinal and joint diseases are caused by wrong gait.

Illnesses related to wrong walking are increasing every year.

We looked at the apps that are already on the market.

Most of them were apps that measured and recorded simple steps and exercise records, such as Samsung Health and Pacer, and there were no apps that judged the walk and corrected it in the right posture.

So We thought our project was competitive enough.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/74b2e39f-fb36-4b64-8300-c93117f616fc/Untitled.png)

Depending on the shape of the gait, the joint movement pattern, force, kinetic energy and positional energy during one cycle, and the surface that touches the ground will vary.

Prevent these diseases if users can correct their gait through wearable devices

Several products have been released due to this need. But they are underutilized and performing poorly. So We decided to make a product that is superior to the existing products and focuses on posture correction.

# Circuit of modules

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ae3181ff-9de5-4f44-973f-6eac32a68264/Untitled.png)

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

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b140c1ce-5c59-484e-8db3-8d59dd33595a/Untitled.png)

1. Plantar pressure patterns

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/113cb903-0893-440a-9c4e-8dae9fb58b87/Untitled.png)

Red : higher pressures than normal gait

Bule : lower pressures than normal gait

(A) : In-toeing gait

(B) : Out-toeing gait

1. Order of Pressure

Normal gait cycle : Rearfoot -> Midfoot -> Forefoot

# Footwear Data