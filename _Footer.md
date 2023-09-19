# Android: Student Course Booking App

This application will implement a basic course selection service for students and instructors. Students will be able to search for a course, instructors will be able to edit details about their own course, and an administrator will manage users and courses.

## Objectives

The purpose of this project is to apply theoretical knowledge learned in class to design a Mobile Application. The project is designed to practice remote development and Agile methodologies, to develop, test, and deploy a product.

The main outcome of the project is the implementation of a Course Booking application for Android devices. Components of the project include: design specification, UML models, graphical assets, and source code. The platform used is Android Studio.

## USER TYPES

The app will be created with three different types of users in mind. The administrator, the instructors, and the students. The administrator manages all possible courses that can be offered to students. The administrator also manages instructors and student accounts. Instructors are able to assign themselves to a course and then specify the course days, course hours, course description, and course capacity. The students are able to search for a course by course code, course name, and course day. They are then able to enroll and unenroll from courses.

The features that must be available for each user are outlined below.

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

## DELIVERABLE DUE DATES

The project is divided into 3 incremental deliverables. Teams are required to complete UML class diagrams for each deliverable by the posted deadlines. The UML diagrams will be submitted through Brightspace. Teams are expected to have their deliverable completed for their deliverable presentation.

### Deliverable 1
In this deliverable, you must implement the user account management component and the admin functionality.
The app must allow users to create user accounts via a sign-up page. Once the user logs in, they should see a second screen with the following message:
Welcome ‘firstname/username’! You are logged in as ‘role’.
To simplify the development, there will be a single pre-created admin account. You can use the username admin and the password admin123. You should be able to create as many instructor and student accounts as desired.

The admin functionality includes creating, editing, and deleting courses. The admin must be able to create a course by entering both a course code and a course name. The admin can also edit both the course code and course name of existing courses. These courses can later be seen by instructors and students in later deliverables. If desired, the admin should be able to delete a course entirely. The other functionality the admin should have been to be able to delete both instructor and student user accounts.

You can use Firebase or SQLite for database support. The TA will ask to see the updates in the database during the deliverable presentation.

### Deliverable 2
In this deliverable, you must implement the instructor functionality.
The instructor user functionality includes viewing all courses and searching for specific ones. The instructor must be able to search using the course code and course name.
If a course has no assigned instructor, the user may assign themselves to be the instructor of that course. If the course already has an instructor, the user is unable to assign themselves as instructor. For courses that they are instructing, the user can add and edit the course days, course hours, course description, and course student capacity. For example: I, an instructor user, search for the course code GYM101. Since there is no assigned instructor, I click a button to assign myself because I would like to teach that course. Now that I am the instructor of GYM101, I select Monday and Wednesday to be the course days. 9 00-10 00am on Mondays and 2 30-3 30pm on Wednesdays. I type a description and set the student capacity to 20. All of this information can be edited later if desired.
For courses they are instructing, the user can also un-assign themselves. When the user un-assigns themselves, all information about the course is deleted. Once the instructor assigns themselves to a course, the course becomes available to the student users.

### Deliverable 3
In this deliverable, you must implement the student functionality as well as finalize the entire application.
The student user functionality includes viewing all courses and searching for specific ones. The student must be able to search using the course code, course name, and day of the week. For example: I, a student user, want to see all courses offered on a Friday. Additionally, student users can view all the details of a course (days, hours, description, capacity).
Another functionality is that student users can enroll into a course. If a student user attempts to enroll into a course that has conflicting hours with an already enrolled course, then the app must show a valid error message. For example: I, a student user, have already enrolled into ART202 on Tuesday at 10 00-11 30am. Then, when I try to enroll into BIO222 that is on Monday and Tuesday at 11 00am-12 00pm, the app will give me an error.
Student users are also able to see a list of all courses that they have enrolled in. Finally, students are able to unenroll from a course.
For the bonus, instructor users should be able to see a list of all student users who have enrolled into a course that they are instructing.
The final report is included with this deliverable and must be submitted in Brightspace.
