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

<img src='/screenshot/Signin.png'   width='30%' height='30%'/>
<img src='/screenshot/login.png'   width='30%' height='30%'/>

<img src='/screenshot/dash.png'  width='30%' height='30%'/>

<img src='/screenshot/class.png' width='30%' height='30%'/>
<img src='/screenshot/material.png'  width='30%' height='30%'/>

<img src='/screenshot/EDITCLASS.png' width='30%' height='30%'/>
<img src='/screenshot/EDITMATERAL.png' width='30%' height='30%'/>
<img src='/screenshot/DELETE.png' width='30%' height='30%'/>
<img src='/screenshot/DELETEC.png' width='30%' height='30%'/>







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
