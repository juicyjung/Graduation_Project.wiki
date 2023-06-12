## 202037071 Jiwoo Jung - Running game in Real life !

### Background
+ There are various running-related apps such as running coach, running tracking, and running analysis, but most of them are focused on recording and analysis. So it doesn't seem fun either.
+ Virtual Run: A non-face-to-face running competition. Prove your records with a variety of learning apps
+ Runday: There are virtual marathons that run together without meeting, but there is a lack of content.
(No 1:1 with others, No rank system, No motivation)
+ Wouldn't it be fun to combine it with a game and add competitive elements? There is no running app made like a game until now.
+ It is not a running record app, but a game app, and it can be seen as an alternative reality game (ARG) that combines online games and reality like Pokémon Go.
+ Usually, in order to raise the level and rank in a game, you have to play the game online, **but in this game you have to run in real life**
+ It can be played anytime, anywhere with users from all over the world.

Elements of a PVP Game
- 1:1 Race / Marathon to decide the winner and loser and rank them through the ranking system

Elements of an RPG
- Raise the level through running and raise the avatar
- Receive rewards, decorate your avatar at the store, and buy things that make you feel fulfilled

By introducing these elements of the game, it gives a strong motivation to running. This is called gamification in technical terms. It could be a PVP game or an RPG.


***


### Necessity of "Running game in Real life"
Woman Sung, Park Chan-hee (1998).the ethics of victory and competition in sportPhilosophy of Motion: Journal of the Korean Physical Education Philosophy, 6(1), 67-88.
> + In sports, the meaning of competition and victory is very important.

Lee Chun-ho, Jang Kyu-sik and Kim Tae-yong (2010).Motivation-driven educational game design.Journal of the Korean Computer Game Association, (21), 47-56.
> + In educational games, learner motivation is a very important factor in enhancing game participation and learning efficiency.
> + Keller's theory of learning design 'ARCS (Attention Revelance Confidence SATISFACTION)' In educational game development, the elements that induce learning motivation of subjects are classified and organized, and the fun elements of the game are applied.
> + For learners who play educational games, it contributes to continuous participation in educational content and improvement of learning effects by using 'fun' and 'interactive', which are important characteristics of the game.

Lee Young-hyun, Kim Hyun-soo and Park Kyu-dong (2021).Research Trends in Rehabilitation Exercise Using Gamification: Focusing on User Motivation.Journal of the Korean Society of Ergonomics, 346-346.
> + Through gamification, it can contribute by developing e-health products and services for patients who need rehabilitation exercise. It's a great motivation.
> + **It is also used for rehabitation, so there is no reason why it is used for exercise.**

***


### Fuction
+ 1:1 Competitive race (rank, friendly match)
> + 2 modes : Who runs the same distance faster? / Who will run far in the same time?
> + Avatar to show the distance that I and the other person have run so far
> + Voice notification when a certain distance is reached or overtaking occurs
> + Communicate with simple emoticons or expressions of emotions (provoking?)

+ Group marathon, solo running
> + a team marathon
> + Who gets to the same distance faster?
> + Avatar shows the distance I've run to date
> + Show Current Rank
> + Mark the distance to the person right in front of you and the distance you run on average
> + Rewards are delivered differently according to rank

+ Running tracking, analysis, and recording. Precision analysis compared to your own records.
> + Analyze learning with data visualization
> + Integrate and analyze a variety of information to provide
> + Sensor information and algorithms used for analysis are undecided
> + It is better to have information such as heart rate, oxygen saturation, etc. using a smartwatch

+ The more you run (alone or race), the more you get, the higher your level gets.

+ Use Rewards to decorate avatars in stores. (Avatar can be seen during the race)
> + Stores sell items that can decorate avatars, such as hats, clothes, pants, and shoes, and emoticons (emotions) that can be used to others

***

### Ranking System
As soon as every game ends, we use Live rating, which changes the rating.
It uses Elo Rating's variant Glicko-1 plus alpha. So it's not like +10 for victory or -10 for defeat

Glicko-1
+ (Weight) × (Actual match result-expected winning rate) is applied to determine the score increasing or decreasing for each game.
+ Disadvantages of Elo: Initial rating is highly uncertain and takes a long time to find a rating that fits the actual performance.
+ To compensate for these shortcomings, in Glico-1, the variance (weight) is set very large at the beginning, so the rating fluctuates greatly. As the record accumulates, the dispersion decreases, and the value gradually stabilizes.
+ If you have a lower rating than your skills, it converges quickly on the real rating, and if you play against an opponent with a large variance, there is less increase or decrease, so even if you lose, there is no big blow.

***

### Smart Shoes
+ Incorrect gait posture causes body imbalance such as spine, joints, and pelvis.
+ Sensors are installed in the inner soles of shoes to collect various information and provide feedback on the wrong posture.
+ This can help improve performance.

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

## 201835531 Jo Yeon Gyeom
### Background
+ Recently, the Metaverse industry is rapidly developing and the development of related technologies is actively progressing
+ At the Mobile World Congress 2022 held in Barcelona, Spain at the end of February, many participating companies introduced Metaverse devices and platforms
+ In addition, there are many non-IT companies that use Metaverse as their new business
+ A Study on the Possibility of Metaverse not only convergence with various entertainment industries but also in various games and education fields
***
### Necssity of Handtracking Machine
+ The key concept for the metaverse space to be perceived as being real is presence
+ If hand tracking is performed using a controller, the weight and discomfort of the controller felt by the hand interfere with immersion within the metaverse, negatively affecting the perception of presence
+ Hand tracking technology with high degree of freedom of movement of hands and fingers increases presence and positively improves metaverse realism
***
### Applicable field
+ Metaverse
	+ Education
	+ Entertainment
	+ Religion

+ Rehabilitation
	+ Rehabilitation of Children with Cerebral Palsy
	+ Stroke small muscle rehabilitation
	+ Rehabilitation of dementia
***
### Introduction of HandTracking
+ Methods for implementing hand tracking include contact types that attach sensors or devices to the body and contactless types that use infrared cameras
+ Contact type -> Hand tracking technology used with glove or controller. Negative effects on presence perception within the Metaverse
+ Contactless type -> Hand tracking technology used in VR device such as Oculus. But it's still incomplete
***
### Configuration & Goal of the Hand Tracking Machine
+ Implement contact type hand tracking gloves
+ Implementation of a contactless type hand tracking camera
+ Use as a complementary form
+ Cross-Comparison -> Proceed with Learning
-> One device alone shows significant accuracy
***
### Technology sharing and precautions
#### Hand Tracking Glove
+ Finger tracking
+ Typing

+ Better accuracy by wearing gloves that are not too big or too small
+ Make sure to distinguish without blooming or folding vaguely

+ Few data for learning -> Actual Datalog Analysis & Learning Required

#### Hand Tracking Camera
+ Block Settings
+ Dragging

+ Show all wrists to improve finger detection accuracy
+ Proper lighting makes it easier to distinguish between the background and the hand

+ Enough data for learning(ex. Google MediaPipe) -> Machine Learning Required
***

## 201735814 Kim seok jin - Real-time Posture correction program
### Background & Necessity
+ Posture correction becomes important as the fourth industrial revolution increases the number of jobs sitting in front of computers for a long time
+ This raises the need for a real-time posture correction program
+ In addition, there are many non-IT companies that use Metaverse as their new business
+ A Study on the Possibility of Metaverse not only convergence with various entertainment industries but also in various games and education fields
***

### Technique
+ Extract skeleton using OpenPose API
+ It always corrects posture with a background program with two cameras
+ Alarm when it is determined that posture needs to be corrected
***
### Detailed Roll of Camera

+ 1.Side Camera - Determine Text Neck
  + Front head angle less than 50 degrees , distance between the ear point and the shoulder(rf it's more than 2.5 cm, Text Neck)
+ 2.Front Camera - Determine Shoulder and neck asymmetry , assist with data from the front camera
  + Use OpenPose's skeleton to determine symmetry
  + Analysis of the length of the cheekbone, the distance between the chin and shoulder 
  + If the length of the cheekbone is longer and the distance between the chin and the shoulder line is closer, judge it as a text neck
***

### Expectation effectiveness
+ Self-awareness and posture correction are more effective than posture correction by wearing aids
+ When use a laptop,this project can be commercialized by using a laptop camera and using only the side camera
