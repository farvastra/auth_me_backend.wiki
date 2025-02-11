# Welcome to the auth_me_backend wiki!


# Project Documentation

This document provides an overview of the key features and technical details for my project. This project is a continuation of my previous Express API backend project and now includes a React frontend with Redux for state management.

---

## 1. MVP Features

### Spots Management (CRUD for Spots)
- **Description:**  
  Allows users to create, view, update, and delete spots.  
- **Key Points:**  
  - Users can add a new spot with details like name, address, city, state, country, latitude, longitude, description, and price.
  - Spots are associated with the logged-in user.
  - The user interface includes forms for adding and editing spots, along with list views for managing them.

### Reviews Functionality
- **Description:**  
  Enables users to add reviews for a specific spot, view all reviews for that spot, and delete their own reviews.  
- **Key Points:**  
  - A user can only submit one review per spot.
  - Reviews include a text comment and a star rating (1-5).
  - The reviews are displayed in a list with options to delete (if owned by the user).

### Additional Features
- **User Authentication:**  
  Secure login and signup flows with session management.
- **API Integration:**  
  Axios is used for handling API requests, with clear endpoints for spots and reviews.
- **UI/UX Enhancements:**  
  Modern styling, responsive design, and interactive components (e.g., delete buttons with icons).

---

## 2. API Routes Documentation

### Spots Routes
- **GET** `/api/spots`  
  Retrieve a list of all spots.
- **GET** `/api/spots/current`  
  Retrieve spots owned by the current logged-in user.
- **POST** `/api/spots`  
  Create a new spot.
- **PUT** `/api/spots/:id`  
  Update an existing spot by its ID.
- **DELETE** `/api/spots/:id`  
  Delete a spot by its ID.

### Reviews Routes
- **GET** `/api/spots/:spotId/reviews`  
  Retrieve all reviews for a specific spot.
- **POST** `/api/spots/:spotId/reviews`  
  Create a review for a specific spot.
- **DELETE** `/api/spots/reviews/:reviewId`  
  Delete a review by its ID (only allowed if the review belongs to the current user).

---

## 3. Database Schema

Below is a simplified representation of the database schema used in this project:

![Database Schema](https://github.com/farvastra/auth_me_backend/blob/master/frontend/public/assets/schema.png)


---

## 4. Redux State Pseudocode

Below is a high-level pseudocode representation of our Redux state structure:

```js
{
  session: {
    user: { 
      id: Number,
      username: String,
      // other user details
    },
    error: null,
    loading: false
  },
  spots: {
    spots: [
      {
        id: Number,
        name: String,
        address: String,
        city: String,
        state: String,
        country: String,
        lat: Number,
        lng: Number,
        description: String,
        price: Number,
        ownerId: Number
      },
      // ...more spots
    ],
    status: "idle" | "loading" | "succeeded" | "failed",
    error: null
  },
  reviews: {
    reviewsBySpotId: {
      // Example structure: Each spotId maps to an array of reviews
      123: [
        {
          id: Number,
          review: String,
          stars: Number,
          userId: Number,
          // Additional review info
        },
        // ...more reviews
      ]
    },
    error: null
  }
}
