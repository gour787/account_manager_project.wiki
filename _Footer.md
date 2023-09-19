# SEG2105 - Introduction to Software Engineering – Fall 2022
## Android Project (20%): Student Course Booking App

This application will implement a basic course selection service for students and instructors. Students will be able to search for a course, instructors will be able to edit details about their own course, and an administrator will manage users and courses.

### INSTRUCTIONS

1. The project will be done in teams of 4. This is the same team as your Lab.
2. You will commit code for each deliverable onto GitHub.
3. You will present your application for each deliverable to the TA via Zoom.
4. Your team must complete a single version of the application with all functionality. For instance, you will NOT have one team member run one functionality on one phone, and another team member run a different functionality on a separate phone. The team must produce a single application.

The purpose of this project is to allow students to apply theoretical knowledge learned in class to a practical application. The project is designed to allow students to learn how to work in teams, develop mobile applications, and test a product. Learning outcomes range from increased understanding of concepts related to software engineering, to overall knowledge of programming for Android, management, and team-relation skills.

The main outcome of the project is the implementation of a Course Booking application for Android devices. Students are to implement all components of the project, from their design specification, UML models, graphical assets, and source code. Students are encouraged to use the available tools in Android Studio but should refrain from copying whole blocks of code from the internet or peers to implement features. Should a group want to use a non-standard tool or API, they should request permission before doing so.

Note that this course does not focus on interface design, therefore the project does not focus on usability aspects. However, students are encouraged to “beautify” their project if they are comfortable. Some design guidelines will be covered in a tutorial session. Android Design Guidelines can be found at: [Android Design Guidelines](https://developer.android.com/design/index.html)

### USER TYPES

The app will be created with three different types of users in mind. The administrator, the instructors, and the students. The administrator manages all possible courses that can be offered to students. The administrator also manages instructors and student accounts. Instructors are able to assign themselves to a course and then specify the course days, course hours, course description, and course capacity. The students are able to search for a course by course code, course name, and course day. They are then able to enroll and unenroll from courses.

The features that must be available for each user are outlined below. Note that these are the minimum required features. You are free to add more features to enrich your app.

### ADMINISTRATOR
| Feature | Description |
| --- | --- |
| Login to an administrator account. | The developer should pre-create such an account with these credentials:<br> - Username: admin<br> - Password: admin123 |
| Create, edit, and delete courses. | - To create a course, the administrator only specifies the course code and course name. No other course information is specified by the admin. For example, the admin wants to add a history course to the list of all courses.<br>   - Course code: HIS101, Course name: History<br>   - The administrator can edit the course code and course name.<br>   - The administrator can delete a course entirely. |
| Delete accounts of instructors and students. | |

### INSTRUCTOR
| Feature | Description |
| --- | --- |
| Create an instructor account and login to that account. | |
| View and search all courses. | |
| Assign themselves as an instructor to a course they would like to teach. | |
| Add and edit the course days, course hours, course description, and course student capacity for the courses they are instructing. | |
| Un-assign themselves from a course, which deletes the course details. | |

### STUDENT
| Feature | Description |
| --- | --- |
| Create a student account and login to that account. | |
| View all available courses. | |
| Search for courses by course code, course name, or by date. | |
| Enroll and unenroll from courses. | |

### DETAILS

The project is to be carried out throughout the session, and students are strongly encouraged to maintain a log of their project activities, as task allocation and project flow are components of the final report that you will submit at the end of the project. We suggest students keep track of duty assignments, with complexity of allocated tasks and completion dates.

Your application must be written in Java and built using Android Studio (you can use another IDE, but the TA will only provide support for Android Studio). You should compile your project against the earliest possible SDK version allowed by the API methods you are using. By the end of the semester, you must implement and present a working application based on the specifications.
