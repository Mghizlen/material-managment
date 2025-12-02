# Materials Management System

An Android application for managing materials and classes within an educational or organizational context. This app provides a streamlined experience for users to navigate between features like material and class management while ensuring secure access via Firebase Authentication.

## Features

- **User Authentication**:
  - Login/logout functionality using Firebase Authentication.
  - Automatic fetching of user profile data from Firestore (e.g., username, email).

- **User Profile**:
  - Displays user details, including profile picture, username, and email address.

- **Navigation**:
  - Easy access to material and class management functionalities through intuitive cards.

- **Secure Logout**:
  - Securely logs out the user and redirects them to the login screen.

## Technologies Used

- **Android (Java)**: Core application development.
- **Firebase Authentication**: User authentication and session management.
- **Firestore**: Storing and retrieving user profile data.
- **ConstraintLayout**: Modern and responsive UI layout.
- **CardView**: Clean and organized navigation interface.

## Screenshots

<img src='/screenshot/Signin.png'/>
<img src='/screenshot/login.png'/>

<img src='/screenshot/dash.png'/>

<img src='/screenshot/class.png'/>
<img src='/screenshot/material.png'/>

<img src='https://github.com/user-attachments/assets/d2511686-e2bc-43fd-925f-f1dd1aa1aa7e' width='30%' height='30%'/>

<img src='https://github.com/user-attachments/assets/799788c8-eb98-4d59-8fb5-49b8b3ceaf54'/>
<img src='https://github.com/user-attachments/assets/984a9719-5cbb-41a7-89ca-a28b79fda980'/>
<img src='https://github.com/user-attachments/assets/2eb45a0a-1220-4282-aa7e-53609f17de95'/>








## Installation

1. Clone the repository:
   ```bash
   https://github.com/Mghizlen/material-managment.git
2. Open the project in Android Studio.<br/>

3. Add your Firebase configuration file (google-services.json) to the app/ directory.<br/>
4. Sync the project with Gradle files.<br/>
5. Run the app on an emulator or physical device.<br/>

## How to Use


+Login: <br/>
-Users can log in using their Firebase credentials.<br/><br/>
+Home Screen:<br/>
-View profile information (username, email).<br/>
-Navigate to "Manage Materials" or "Manage Classes" sections.<br/><br/>
+Logout:<br/>
-Use the "Logout" button to securely end the session and return to the login screen.<br/><br/>
+Future Enhancements:<br/>
-Add real-time updates for materials and classes.<br/>
-Integrate push notifications for new materials or updates.<br/>
-Include a role-based system for administrators and general users.<br/>
