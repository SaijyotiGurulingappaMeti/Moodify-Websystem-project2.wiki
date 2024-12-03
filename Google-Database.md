# Part 1

We chose Firestore as the database for Moodify due to its scalability, real-time data synchronization, and seamless integration with other Google Cloud services. Firestore’s NoSQL structure allows flexibility in storing and managing unstructured data, making it ideal for handling diverse user data such as images, metadata, and API responses.

Firestore organizes data into collections and documents, offering a hierarchical and schema-less structure. 

## Here's how the data for Moodify is stored:

_**1. Users Document**_:

<img width="1470" alt="Screenshot 2024-12-02 at 3 40 37 PM" src="https://github.com/user-attachments/assets/517cd937-6e46-4db0-843b-04747ab0a4ed">


***



_**2. Pin-Emotion Document:**_

<img width="1470" alt="Screenshot 2024-12-02 at 3 40 49 PM" src="https://github.com/user-attachments/assets/fae658b8-c131-42ce-8d2a-759904c8fc3f">

***


_**3. Pin-User-SpotifyTracks:**_

<img width="1470" alt="Screenshot 2024-12-02 at 3 41 02 PM" src="https://github.com/user-attachments/assets/ab1e924d-eda7-4065-b498-c7ae545e2ba1">

***

# Part 2:

## Database before saving new pin:

_**User Document:**_

![Image 12-2-24 at 4 13 PM](https://github.com/user-attachments/assets/acccab30-f0b3-4a3d-be2e-33b54a6e44b8)



***

_**Pin-Emotion Document:**_

<img width="1470" alt="Screenshot 2024-12-02 at 4 07 35 PM" src="https://github.com/user-attachments/assets/a80e45c4-470c-4c6f-aae4-c0172be5234e">


***


_**Pin-User-SpotifyTracks:**_


<img width="1470" alt="Screenshot 2024-12-02 at 3 54 37 PM" src="https://github.com/user-attachments/assets/c86d9231-6913-447b-8a7f-55f250d2df81">


***

***

## Database After Saving a new pin:

_**User Document:**_

<img width="1160" alt="Screenshot 2024-12-02 at 4 15 04 PM" src="https://github.com/user-attachments/assets/66c6d1cb-da5d-4168-a8c9-9566e072e798">


***
_**Pin-Emotion Document:**_

![Image 12-2-24 at 4 11 PM](https://github.com/user-attachments/assets/1eab5cbc-b3fc-4ca5-8907-e0d1643fd49f)

***
_**Pin-User-SpotifyTracks:**_


![Image 12-2-24 at 4 05 PM](https://github.com/user-attachments/assets/a598944c-2e2f-478d-8153-26c5bb942627)

## Code Snippets:

### 1. Storing User Data:

<img width="1119" alt="Screenshot 2024-12-02 at 3 49 56 PM" src="https://github.com/user-attachments/assets/abdffbb8-6ed7-407e-b3c0-a26c439cff8e">


***


### 2. Storing Pin-Emotion:

<img width="960" alt="Screenshot 2024-12-02 at 3 50 17 PM" src="https://github.com/user-attachments/assets/361a1c4e-5858-4e98-b557-df4dd23f15fd">

***

### 3. Storing Pin-User-SpotifyTracks:

<img width="1123" alt="Screenshot 2024-12-02 at 3 50 50 PM" src="https://github.com/user-attachments/assets/d01e48ef-ce0d-446b-b0f2-380693c25f60">


***


### 4. Fetching Pin-User-SpotifyTracks from Database

<img width="621" alt="Screenshot 2024-12-02 at 3 51 06 PM" src="https://github.com/user-attachments/assets/8ed505c6-efcb-40f1-b4f2-18b417fef0e3">

***

### 5. Delete Tracks:

<img width="595" alt="Screenshot 2024-12-02 at 3 51 24 PM" src="https://github.com/user-attachments/assets/15177d9a-a402-4458-ae68-101cdc851034">



 