# 201835506 Lim Dong Hyeok
## Clothes recommendation

### Background and Necssity of Clothes recommendation
- Every morning everyone has a hard time deciding what to wear in the morning according to the temperature of the day
- Currently, there are many apps related to clothes, and they recommend clothes according to the weather of the day, but there are no apps that recommend clothes based on the clothes they have in the closet, and they do not recommend them according to their preferences (casual, dandy, etc.).

### Flow
- The user's clothes are photographed.
- Use OpenCV technology to remove the background of clothes.
- Classify clothes by clothing recognition model CNN.
- Classify and add clothes to the closet by type.
- Today's weather information is obtained using the weather API.
- recommend clothes according to the weather and preference of the day.

### Technique
- Data Crawling (for dataset)
  - Categorize images through web parsing
    - Item and utilization of clothes Seasonal classification
    - Categorize what style it is
    - Color classification to match through images of products on the web
- OpenCV
  - Remove background when taking pictures
    - When taking pictures of clothes, the learning accuracy is increased by excluding the background except for the clothes.
- CNN
  - Clothing recognition model (identify the type of clothing)
   - By learning the classified dataset, the image of the clothing model photographed by the user is classified and stored.
- TF-IDF Algorithm
  - Similarity check algorithm -> Recommend clothes based on clothes in the closet
   - Among the clothes in the closet, we recommend the highest value based on the current temperature and style of clothes.

## Posture Correction Program

### Background and Necssity of Posture Correction Program
- Recently, as the use of the Internet and smartphones has increased, more people sit on their desks and watch monitors during work.
- As a result, turtle neck syndrome occurs a lot, and turtle neck syndrome has a higher incidence rate as the age increases and the lack of muscles, but these days when people use computers a lot, it occurs regardless of age or gender.
- In fact, according to the number of patients treated with turtle neck syndrome according to the National Institute of Health Insurance Review and Assessment's statistics on diseases of interest, it increased by about 17% to 1,915,656 in 2015, 2,056,633 in 2017, and 2,241,679 in 2019, accounting for 18% of all patients.
- Existing apps and programs exist, but they are limited to wearable devices or smartphones.

### Technique
- CNN
  - Openpose (Determining if it's a turtle neck (wrong posture))
   - OpenPose is a branch of Human Pose Estimation that accurately predicts a person's body, face, and finger joints with only one camera, allowing them to infer body joints.
   - When sitting, the profile and front view are recognized by the camera and implemented as OpenPose, the position and distance of the shoulder, cheekbones, and jaws can be measured, and the slope can be calculated using them.

### Criteria
- Turtle neck Criteria(side)
  - Determination of Turtle Neck by Head Angle
  - Horizontal distance between the dew point and the perpendicular line of the shoulder
- Turtle neck Criteria(front)
  - Symmetric measurement by measuring the tilt of the cheekbones and shoulders
  - Measurement of the distance between the jaw and shoulder line

### How
- Raspberry Pi's camera (or smartphone camera) is placed on the side to interlock the measured data with the data of the front camera.
- Measure the front data using the laptop's camera, calculate the value using the side camera's data, and notify if the posture is incorrect.

### Flow
- Set the user-friendly initial value through side-to-face and frontal shots with the camera.
- Detect posture changes with the camera.
- Use algorithms to determine posture using reference values.
- If bad posture is maintained, correct posture through notification.
