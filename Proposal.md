Welcome to the Moodify wiki!

# **Proposal**


***

### **Done By-**

 **Group 2**

**Akanksh Ramanagara Vijaykumar- gs4561**

**Saijyoti Gurulingappa Meti- qr8600**

 **Jaidev Sai Sunkara- kk7405**


***

### **1 App Purpose:**

Moodify is a web application designed to analyze emotions from users' Facebook photos and provide personalized song recommendations. The app retrieves images from a user’s Facebook account, processes them using the Google Vision API to detect emotions, and recommends music based on the dominant emotions present in the photos. The results are stored in Google Firestore for future retrieval.


Moodify uses the Spotify or YouTube API to recommend songs by mapping the detected emotions (such as happiness, sadness, anger, etc.) to specific music genres or moods. This personalized music selection ensures users receive song recommendations matching their emotional state.

***

### **2 Framework and Platform Choices:**

We are using the ERN (Express, React, NodeJS) stack to build the SPA. The app will be deployed using Google Cloud Run or Google App Engine for a seamless, serverless deployment. We chose Firestore for its real-time capabilities and ease of integration with Google Cloud services.


***

### **3 Mockup of Interface:**

Login/Sign-Up Page:



![WhatsApp Image 2024-10-22 at 15 25 59 (1)](https://github.com/user-attachments/assets/28e66e0c-8bf1-47a8-8799-83d2bbfce699)



***

Application Landing Page:



![WhatsApp Image 2024-10-22 at 15 26 00](https://github.com/user-attachments/assets/c7fcc4f0-7dfb-41c5-a471-9300b14464e5)



***

Image/Photo Upload Interface:


![WhatsApp Image 2024-10-22 at 15 25 59](https://github.com/user-attachments/assets/f6b595cf-0401-4c1c-82f2-cfb302b12a14)


***


Song Recommendation through Emotion Mapping:

![WhatsApp Image 2024-10-22 at 15 26 00 (1)](https://github.com/user-attachments/assets/f35db208-d0f7-427d-9999-99439b750465)



***





### **Overall Working of the Web Application:**

![WhatsApp Image 2024-10-23 at 14 46 04](https://github.com/user-attachments/assets/916f1c9a-0026-45a8-a49d-4f0435ce7746)




![WhatsApp Image 2024-10-23 at 14 36 59](https://github.com/user-attachments/assets/cb68e36c-5859-4a88-9b24-1e12757890d7)




* _**User Interaction:**_

The user logs into the Moodify app and grants permission to access their photos via the Facebook API.


* _**Photo Retrieval and Storage:**_

The app retrieves user photos from the Facebook API and stores them in FirestoreDB.


* _**Emotion Detection:**_

The stored photos are sent to the Google Vision API for emotion analysis. This API detects emotions such as happiness, sadness, anger, or neutral expressions.


* _**Emotion-to-Song Mapping:**_

Based on the detected emotions, the Moodify application maps these emotions to corresponding musical preferences. 

> For example:


> Happiness might map to upbeat or energetic songs.


> Sadness might map to slower, mellow songs.


> Anger could map to intense or high-energy songs.


> Neutral might map to calming or balanced songs.


The song recommendation system handles this emotion-to-song mapping logic within the application.


* _**Request to Spotify/YouTube API:**_

Once the emotion is mapped to a music category, the song recommendation system sends a request to either the Spotify API or the YouTube API to fetch songs that match the emotional mood.


* _**Return and Display:**_

The Spotify or YouTube API returns a list of song recommendations, which the Moodify app displays to the user, providing music tailored to the user's emotional state.

***

### **4 Data Flow & Storage:**

Moodify retrieves photos from the Facebook Graph API, stores them in Firestore, and sends them to the Google Vision API for emotion analysis. The API detects emotions in the images (such as joy, sorrow, anger), and based on the dominant emotion, a song recommendation is generated. The app uses the Spotify or YouTube API to recommend songs by mapping detected emotions to specific song categories, ensuring the recommendations align with the user’s mood.

***

### **5 Song Recommendation Logic:**

The recommendation system in Moodify plays a key role in matching detected emotions to music genres or specific songs, enhancing the user's listening experience based on their emotional state. 

Emotion Detection: When the Google Vision API detects an emotion like joy, sadness, anger, or surprise in a user’s photo, it identifies the dominant emotion present.

Emotion-to-Genre Mapping: Each detected emotion is mapped to a specific music genre or a set of songs that aligns with that emotional tone. The recommendation system uses this mapping logic to decide which types of songs best suit the emotion:

* Joy: Triggering genres like upbeat pop, dance, or electronic music that are energetic and positive.
* Sadness: Suggesting mellow or acoustic tracks with slower tempos, often from genres like indie, soft rock, or ballads that evoke introspection and calmness.
* Anger: Recommending intense music such as hard rock, rap, or metal that matches the high energy of the emotion.
* Surprise: Offering dynamic or eclectic genres, such as experimental, jazz, or alternative, to match the unpredictability of this emotion.
* Neutral/Calm: Providing a balance of genres, like lo-fi or chillhop, which promote relaxation and are neither too energetic nor too 
mellow.

Personalized Recommendations: The recommendation system uses the Spotify or YouTube API to find specific songs from these genres that match the user's detected emotional state. The API call includes parameters for music styles, mood-based categories, or specific track IDs.


Dynamic Playlist Creation: Based on the user's detected emotion, the system may curate a dynamic playlist with songs that fit their current mood. For example, if the system detects joy, it might generate a playlist with energetic, uplifting songs from artists in the pop or dance genres.

Song Recommendation Delivery: Once the API fetches the recommended songs, they are displayed to the user within the Moodify app. This ensures the user gets a music experience that reflects their current feelings, enhancing emotional resonance through music.

This emotion-to-genre mapping allows Moodify to provide not just random song suggestions but emotionally tailored playlists, making the music recommendations feel more personal and meaningful for the user.

