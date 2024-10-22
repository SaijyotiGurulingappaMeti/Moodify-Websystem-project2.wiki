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

Moodify is a web application designed to analyze emotions from users’ Facebook photos and provide personalized song recommendations. The app retrieves images from a user’s Facebook account, processes them using the Google Vision API to detect emotions, and recommends music based on the dominant emotions present in the photos. The results are stored in Google Firestore for future retrieval.


***

### **2 Framework and Platform Choices:**

We are using the ERN (Express, React, NodeJS) stack to build the SPA. The app will be deployed using Google Cloud Run or Google App Engine for a seamless, serverless deployment. We chose Firestore for its real-time capabilities and ease of integration with Google Cloud services.


***

### **3 Mockup of Interface:**

![Image 10-21-24 at 6 23 PM](https://github.com/user-attachments/assets/52595822-39a4-4c66-adbb-3e0b3faea92f)


### **Overall Working of the Web Application:**

![Image 10-21-24 at 5 41 PM](https://github.com/user-attachments/assets/9768cbe6-a76b-4ff2-9983-996f04138ef9)


The process begins when the user logs into the application, which uses the Facebook API to request access to the user's photos. Once the photo is received, it is stored in Firestore, Google Cloud's NoSQL database. The photo is then sent to the Google Vision API for emotion analysis, which returns the emotional data back to the application. Based on this analysis, the application communicates with a song recommendation system to provide mood-based music suggestions. These song recommendations are then displayed to the user in the Moodify application.


***

### **4 Data Flow & Storage:**

Moodify retrieves photos from the Facebook Graph API, stores them in Firestore, and sends them to the Google Vision API for emotion analysis. The API detects the emotions in the images (like joy, sorrow, anger), and based on the dominant emotion, a song recommendation is generated. This data, including the photo URL, detected emotions, and song recommendations, is stored in Firestore.


***

### **5 Song Recommendation Logic:**

The recommendation system will map each emotion to a specific genre or set of songs. For example, 'joy' might trigger upbeat pop songs, while 'sadness' could suggest mellow acoustic tracks.
