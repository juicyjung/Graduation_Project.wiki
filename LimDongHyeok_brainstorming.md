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

