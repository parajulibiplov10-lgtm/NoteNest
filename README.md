# NoteNest — Student Learning & Quiz Management Platform

**A web-based learning platform for students and teachers, built with JavaScript, HTML, CSS, and Firebase.**

NoteNest is designed to help students organize learning materials, practice through quizzes, and communicate with other registered users. The application provides separate student and teacher experiences using Firebase Authentication and Cloud Firestore.

## Project Overview

NoteNest combines learning tools, user authentication, quiz management, and in-app messaging into a multi-page web application.

The project focuses on full-stack web development concepts, including user authentication, database integration, role-based navigation, dynamic content, and asynchronous JavaScript operations.

## Key Features

### User Authentication and Role-Based Navigation

- Email and password login using Firebase Authentication.
- Student and Teacher/Admin roles stored in Cloud Firestore.
- Automatic redirection to the appropriate homepage after login.
- Authentication state monitoring to identify signed-in users.
- Logout functionality with session cleanup.
- Role-aware navigation between application pages.

### Student Learning Tools

- Study notes and learning material organization.
- Digital flashcard functionality.
- Interactive quiz pages.
- Student quiz-taking interface.
- Quiz-related JavaScript modules for handling questions and results.

### Teacher Tools

- Separate Teacher/Admin homepage.
- Quiz creation interface.
- Quiz listing and management pages.
- Student score viewing interface.
- Teacher-oriented learning management workflows.

### In-App Messaging

NoteNest includes an internal messaging system powered by Cloud Firestore.

Users can:

- Send messages to other registered users using their email addresses.
- Enter a subject and message body.
- View received messages in their inbox.
- See the sender's email and message timestamp.
- Delete messages from their inbox.
- Receive feedback when a recipient cannot be found or a message fails to send.

Messages are stored in Firestore and associated with recipient user IDs.

### Firebase Integration

The application uses Firebase services for backend functionality.

| Firebase Service | Purpose |
|---|---|
| Firebase Authentication | Email/password login and user sessions |
| Cloud Firestore | User roles, messages, and application data |
| Firebase Storage | Initialized for application storage integration |
| Firebase Analytics | Initialized for analytics integration |

## Technology Stack

| Technology | Usage |
|---|---|
| HTML5 | Application pages and forms |
| CSS3 | Layout, navigation, and responsive styling |
| JavaScript ES6+ | Application logic and DOM manipulation |
| Firebase Authentication | User authentication |
| Cloud Firestore | Database queries and document operations |
| Firebase JavaScript SDK | Integration with Firebase services |
| Git & GitHub | Source control and project hosting |

The application uses Firebase JavaScript SDK version `12.5.0` in the supplied modules.

## Project Structure

The project is organized into separate HTML, JavaScript, and CSS files.

Representative files and modules include:

```text
NoteNest/
├── main/
│   └── firebase.js
├── login/
│   ├── auth.js
│   └── portals/
│       ├── HTML/
│       │   ├── login.html
│       │   ├── student_homepage.html
│       │   └── teacher_homepage.html
│       └── portal.js
├── inbox/
│   └── inbox.js
├── quiz/
│   ├── quiz_handler.js
│   ├── quiz_home_page.js
│   ├── quiz_list.js
│   ├── quiz_take.js
│   └── teacher_scores.js
├── styles.css
└── README.md
```

*This is an illustrative structure based on the supplied files and screenshots. The actual repository may contain additional folders or different paths.*

## Application Workflow

### 1. User Login

The user enters an email address and password.

Firebase Authentication validates the credentials.

The application then retrieves the user's role from the Firestore `users` collection.

Depending on the role, the user is redirected to either the student or teacher homepage.

### 2. Student Experience

Students can access their learning interface and navigate to study-related features such as notes, flashcards, and quizzes.

### 3. Teacher Experience

Teachers access a separate interface for quiz-related activities, including quiz creation and student score viewing.

### 4. Messaging

A signed-in user enters a recipient's email address, subject, and message.

The application searches the Firestore `users` collection for the recipient.

If the recipient exists, a new document is created in the `messages` collection with the sender, recipient, message content, and server timestamp.

The recipient can retrieve and delete received messages through the inbox interface.

## Database Design

The supplied source code uses the following Firestore collections.

### Users Collection

Stores registered user information used by the application.

Relevant fields include:

- User ID
- Email
- Role (`student`, `teacher`, or `admin`)

### Messages Collection

Stores internal messages.

Relevant fields include:

- `toUid`
- `toEmail`
- `fromUid`
- `fromEmail`
- `subject`
- `body`
- `createdAt`

Additional collections may be used by the quiz and learning modules.

## Installation and Setup

### Prerequisites

- Modern web browser
- Code editor such as Visual Studio Code
- Firebase project
- Firebase Authentication enabled
- Cloud Firestore database
- Local development server

### Setup Instructions

1. Clone the repository:

   ```bash
   git clone https://github.com/parajulibiplov10-lgtm/NoteNest.git
   ```

2. Open the project folder in your code editor.

3. Create or configure a Firebase project.

4. Enable Email/Password authentication in Firebase Authentication.

5. Configure Cloud Firestore and appropriate security rules.

6. Update the Firebase configuration in `firebase.js` for your project.

7. Run the application using a local development server.

8. Open the application's login page in your browser.

**Note:** Firebase configuration values are not substitutes for security rules. Firestore access must be protected through appropriate authentication and authorization rules.

## Security Considerations

- Firebase Authentication handles user sign-in.
- User roles are retrieved from Cloud Firestore.
- The application uses authentication state checks before accessing protected workflows.
- Firestore security rules must enforce user permissions independently of client-side navigation.
- Sensitive credentials, service account keys, and private tokens should never be committed to GitHub.

## Skills Demonstrated

- JavaScript ES6+ programming
- DOM manipulation
- Firebase Authentication
- Cloud Firestore CRUD operations
- Asynchronous programming and Promises
- Role-based application navigation
- HTML and CSS development
- Client-side form validation
- Modular JavaScript architecture
- Debugging and error handling
- Git and GitHub version control

## Future Improvements

Potential enhancements include:

- Improved responsive design for mobile devices
- Expanded quiz analytics and performance reports
- Real-time inbox updates
- Improved search and filtering for study materials
- Stronger automated testing
- Accessibility improvements
- Additional teacher and student collaboration tools

## Author

**Biplov Parajuli**

Computer Science | Software Engineering | Web Development

GitHub: [parajulibiplov10-lgtm](https://github.com/parajulibiplov10-lgtm)

## Repository

[NoteNest on GitHub](https://github.com/parajulibiplov10-lgtm/NoteNest)
