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

### Elements of a PVP Game
- 1:1 Race / Marathon to decide the winner and loser and rank them through the ranking system

### Elements of an RPG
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