# **Firestore Database Setup and Usage**

## **Part 1: Database Setup and Structure**

### **Chosen Database**
The app uses **Firestore**, a NoSQL cloud database, to store and manage user data efficiently.

### **Data Structure**
#### **Collections:**
1. **savedPlaces**
   - **Fields:**
     - `address`: Full address of the saved place (e.g., "Old Hillary Rd, Hayward, CA 94542, United States").
     - `imageUrl`: URL of the image stored in Firebase Storage.
     - `name`: Name of the saved place (e.g., "East Bay Monument").
     - `placeId`: Unique identifier for the place.
     - `savedAt`: Timestamp when the place was saved.
     - `userId`: ID of the user who saved the place.

2. **users** (not explicitly shown in screenshots but used for managing user information).

### **Storage Integration**
- **Firebase Storage** is used to manage images associated with saved places.
- Images are stored under the folder `travel-images`, and their URLs are linked in Firestore documents.
![IMG-20241203-WA0005](https://github.com/user-attachments/assets/cd45903b-14fe-4ad6-b936-9f9a881b4011)




---

## **Part 2: Data Operations and Queries**

### **1. Adding Data**
When a user saves a new place in the app:
- A new document is added to the `savedPlaces` collection.
- Example query:
  ```javascript
  db.collection("savedPlaces").add({
      address: "Old Hillary Rd, Hayward, CA 94542, United States",
      imageUrl: "https://firebasestorage.googleapis.com/v0/b/travel-app...",
      name: "East Bay Monument",
      savedAt: new Date().toISOString(),
      userId: "KfxBMwb8vWXXlbu8QQyHKYUnX7p1"
  });
