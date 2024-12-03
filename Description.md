## Screenshot showing history of commits:

<img width="1464" alt="Screenshot 2024-12-02 at 09 15 36" src="https://github.com/user-attachments/assets/f593604d-9e0e-4090-9c0e-4d2ff57c4048">


***

##  5 screenshots taken over time showing the changes in your Issue board as work was done on the project:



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


## Major code file and its function.

### Our major code file is: Server.js

The following are its functionality: 

1. **Pinterest API Integration**:

*Enables users to log in using Pinterest credentials and access their saved pins.
*The /auth/login endpoint manages user authentication via Pinterest.
*The /auth/pins endpoint retrieves user pins with pagination support.
*Stores user details and pins in Firestore for future use.

2. **Google Vision API**:

* Analyzes images (pins) to detect emotions using facial recognition.
* Processes emotions like joy, sorrow, anger, and surprise.
* Determines the dominant emotion from each image.
* Sends emotion data to the AI model for generating personalized music preferences.

3. **Generative AI Integration (Google Gemini)**:

* Translates detected emotions into music attributes (e.g., tempo, energy, danceability).
* Uses these attributes to recommend suitable music genres and styles.
* Queries the Gemini API to get personalized Spotify track recommendations.
* Incorporates user-defined genres to fine-tune recommendations.


4. **Spotify API Integration**:

* Authenticates using the client credentials flow for secure API access.
* Fetches detailed Spotify track data, including track names, artists, and previews.
* Matches tracks with AI-generated preferences and user emotions.
* Provides links and metadata for playing recommended tracks in the app.


5. **Firestore Database**:

* Stores user profiles, Pinterest pins, detected emotions, and track recommendations.
* Supports CRUD operations for music data linked to specific users and pins.
* Enables efficient data retrieval and updates for personalized recommendations.
* Helps track user interaction history and recommendation performance.

6. **Session Management**:

* Manages user authentication sessions using express-session.
* Stores access tokens for Pinterest and Spotify securely.
* Ensures users remain logged in across requests with token refresh mechanisms.
* Supports logout and session cleanup for security and efficiency.

7. **Dynamic Music Recommendations**:

* Combines emotion detection and AI-generated music preferences.
* Leverages Spotify’s library to provide personalized song matches for each pin.
* Adapts recommendations based on user interactions and updated data.
* Offers real-time feedback on tracks to refine future recommendations.


8. **RESTful APIs for Frontend**:

* Provides endpoints for managing user sessions and retrieving saved pins.
* Offers APIs to analyze image emotions and fetch recommended tracks.
* Supports frontend operations like updating, deleting, and displaying data.
* Ensures smooth communication between the frontend and backend services.