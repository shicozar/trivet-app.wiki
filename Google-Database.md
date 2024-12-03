# Google Database Setup

## Part 1: Database Setup and Structure

For the **TravelIt** app, we have chosen **Google Firestore** as our database solution. Firestore is a NoSQL database that allows for flexible, scalable storage, and real-time synchronization. We use Firestore to store user data, image analysis results, and travel recommendations.

### Database Structure:
The database is structured into the following collections:

- **Users**: Stores user-specific information such as their user ID, name, and profile details.
  - Example document:
    - userID: string
    - name: string
    - email: string

- **ImageAnalysis**: Stores the results of images uploaded by users, including detected objects, landmarks, and scenes.
  - Example document:
    - imageID: string
    - userID: reference to user
    - analysisResult: array of detected labels

- **TravelRecommendations**: Stores travel suggestions generated based on the analysis of images.
  - Example document:
    - recommendationID: string
    - userID: reference to user
    - recommendations: array of places (name, description, etc.)

- **SavedDestinations**: Stores user-selected destinations for future reference.
  - Example document:
    - userID: reference to user
    - destinationID: string
    - destinationName: string

## Part 2: Data Management (Add, Update, Remove)

### Adding Data:
Data is added to Firestore when users upload images or make travel recommendations. For instance, when an image is uploaded, the analysis result from the **Google Vision API** is stored in the **ImageAnalysis** collection.

Example query for adding image analysis data:

```javascript
const imageRef = db.collection("ImageAnalysis").doc(imageID);
imageRef.set({
  userID: userRef,
  analysisResult: labelsDetectedByVisionAPI,
});
