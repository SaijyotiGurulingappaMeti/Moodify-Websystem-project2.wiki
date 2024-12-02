* Screenshot showing history of commits:

<img width="1464" alt="Screenshot 2024-12-02 at 09 15 36" src="https://github.com/user-attachments/assets/f593604d-9e0e-4090-9c0e-4d2ff57c4048">


***

* 5 screenshots taken over time showing the changes in your Issue board as work was done on the project:



<img width="1433" alt="Screenshot 2024-12-02 at 09 11 07" src="https://github.com/user-attachments/assets/e0355676-d7f6-4d10-9cd9-ccf79ce28d75">


***

<img width="1465" alt="Screenshot 2024-12-02 at 09 11 28" src="https://github.com/user-attachments/assets/6990e5a8-3668-4338-a676-a7ef83de603b">


***

<img width="1470" alt="Screenshot 2024-12-02 at 09 11 42" src="https://github.com/user-attachments/assets/28ecb3d2-cad1-4731-85f7-249582798851">


***

<img width="1470" alt="Screenshot 2024-12-02 at 09 11 57" src="https://github.com/user-attachments/assets/445c4953-7e4a-4a17-8282-4c1d3f4b7164">



***

<img width="1470" alt="Screenshot 2024-12-02 at 09 12 11" src="https://github.com/user-attachments/assets/e8c8fd8a-90fa-4ac0-8c7d-ca182dc4efbd">


***


* Major code file and its function.

Our major code file is: Server.js

The following are its functionality: 

1. **Pinterest API Integration**:

* Users can log in with their Pinterest accounts to retrieve and store user details and saved pins in Firestore.
* The /auth/login and /auth/pins endpoints handle authentication and pin fetching, including pagination support.

2. **Google Vision API**:

* Detects emotions from images (pins) through facial analysis using the Vision API.
* Processes emotions like joy, sorrow, anger, and surprise and determines the most probable emotion.

3. **Generative AI Integration (Google Gemini)**:

* Generates music attribute preferences (e.g., tempo, energy, danceability) based on detected emotions.
* Recommends Spotify tracks using these attributes and the specified genre.

4. **Spotify API Integration**:

* Authenticates using client credentials and fetches detailed Spotify track data matching recommendations from the AI model.

5. **Firestore Database**:

* Stores user data, pin data, detected emotions, and associated Spotify track recommendations.
* Supports operations like fetching, saving, updating, and deleting music data tied to specific pins and users.

6. **Session Management**:

* Maintains user authentication state and access tokens for Pinterest and Spotify using express-session.

7. **Dynamic Music Recommendations**:

* Combines emotion detection, AI-based music preference generation, and Spotify's vast music library to provide personalized song recommendations for each pin.

8. **RESTful APIs for Frontend**:

* APIs for managing user sessions, retrieving pins, analyzing images, fetching recommended tracks, and managing database records for smooth frontend integration.
