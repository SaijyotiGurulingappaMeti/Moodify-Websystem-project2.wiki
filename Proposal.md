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


<img width="1321" alt="Screenshot 2024-10-24 at 10 45 24 AM" src="https://github.com/user-attachments/assets/640f490b-9194-4075-b7b0-6a7d47230d13">






<img width="1418" alt="Screenshot 2024-10-24 at 10 44 06 AM" src="https://github.com/user-attachments/assets/5f24139f-bbcf-4eaf-87cc-d6df0a43df35">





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

The overall approach to mapping emotions to songs involves finding songs whose audio characteristics align with the emotional qualities desired by the user. Here’s a step-by-step explanation of how this mapping from emotion to song is achieved:

1.⁠ ⁠Defining Emotion Presets

The first step is to establish a set of emotion presets, which represent how different emotions can be translated into specific musical characteristics. These presets are created by mapping various emotions (such as Happy, Sad, Angry, etc.) to numerical values for audio features:

* Acousticness: Degree of acoustic sound (higher values for calmer emotions like Sad, lower for intense emotions like Angry).
* Danceability: How suitable the song is for dancing (higher values for positive emotions like Happy).
* Energy: Intensity or activity level (higher values for emotions like Angry, lower for emotions like Fear).
* Instrumentalness: Whether the track is mostly instrumental or has vocals.
* Valence: Indicates how positive or negative the track sounds (higher for Happy, lower for Sad).
* Tempo: Speed of the song in beats per minute (BPM) (higher tempo for Surprise, lower for Sad).


These presets serve as target values for each emotion, providing a reference point for the kind of musical characteristics that typically correspond to those feelings.

2.⁠ ⁠Matching Songs to Emotional Characteristics

Once the emotion presets are established, the process of finding songs that match these emotional qualities begins:

* Filter the Dataset: The system can filter the song dataset based on the user's preferences, such as genre (e.g., Pop, Jazz) and release year range. This narrows down the pool of potential songs.
* Use Audio Features as Input: The audio features of each song in the filtered dataset (e.g., acousticness, danceability, energy, etc.) are compared against the target values defined by the emotion presets.

3.⁠ ⁠Finding the Closest Matching Songs

To find songs that closely match the desired emotional qualities, the Nearest Neighbors algorithm is employed:

* Search for Similar Audio Characteristics: The algorithm searches for songs in a multi-dimensional space where each dimension represents one of the audio features (like energy, danceability, etc.). It identifies songs whose audio feature values are closest to the target values from the emotion presets.
* Distance Metric: The similarity between songs and the target emotional preset is usually measured using a distance metric (e.g., Euclidean distance). Songs with feature values closer to the preset are considered better matches.

Rules for emotion mapping:

emotion_presets = {

    'Angry': {'acousticness': 0.2, 'danceability': 0.6, 'energy': 0.8, 'instrumentalness': 0.1, 'valence': 0.3, 'tempo': 140.0},

    'Disgust': {'acousticness': 0.5, 'danceability': 0.3, 'energy': 0.4, 'instrumentalness': 0.2, 'valence': 0.2, 'tempo': 100.0},

    'Fear': {'acousticness': 0.7, 'danceability': 0.3, 'energy': 0.2, 'instrumentalness': 0.5, 'valence': 0.1, 'tempo': 90.0},

    'Happy': {'acousticness': 0.4, 'danceability': 0.8, 'energy': 0.7, 'instrumentalness': 0.1, 'valence': 0.9, 'tempo': 120.0},

    'Sad': {'acousticness': 0.8, 'danceability': 0.2, 'energy': 0.2, 'instrumentalness': 0.3, 'valence': 0.1, 'tempo': 80.0},

    'Surprise': {'acousticness': 0.4, 'danceability': 0.7, 'energy': 0.6, 'instrumentalness': 0.2, 'valence': 0.7, 'tempo': 130.0},

    'Neutral': {'acousticness': 0.5, 'danceability': 0.5, 'energy': 0.5, 'instrumentalness': 0.2, 'valence': 0.5, 'tempo': 110.0},

}


4.⁠ ⁠Returning Recommended Songs

After finding the songs that are closest to the emotional preset, the system returns a list of recommended songs. These songs are expected to evoke the desired emotion based on how closely their audio characteristics match the preset values.

The process of mapping emotions to songs is essentially about translating the qualitative nature of emotions into quantitative audio characteristics. By using predefined emotion presets, the system can compare the characteristics of songs and find those that best match the emotional qualities associated with the user's desired state. This approach leverages the relationship between musical features (like tempo, energy, and valence) and human emotional perception to deliver emotionally resonant song recommendations.






