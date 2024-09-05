# Should Rewrite
Seperate the questionnaireComponent so it has a manager or top part that holds navagting and a component which loads the questions, so it can have way more types if the interface gets extended.

# Bugs
When navagating between components like in login page and other, it will sometime not regonize that rolls have changed or data. Make it reset

# How the Frontend Works
## Authentication
A JWT token is currently used as Authentication.
### Logout or reset
A **local storage** token and mock data(If used) lays there so if you need to logout but can't due to a bug, remove that token

## Mock Data and Real Data
The app uses services for both authentication and data. These services can switch between mock and real data easily. You can choose to use either version depending on your needs, and the app will work the same way.

## Navigation
The app starts at the login page. After logging in, users are taken to either the dashboard or the questionnaire page.

Dashboard: Admins and Teachers can view and manage tasks here.

Admin Dashboard:
Admins in their current form can only create and edit templates and their questions and options inside of it and can assign both students and teachers to a questionare with a specfic template.

Teachers Dashboard:
Teachers can now only look at

Questionnaire: Both Students and Teachers go to the questionnaire page, where they can answer their given questionnaire.
This setup ensures users see the right content based on their role.

# Images
## Teacher Dashboard:

![image](https://github.com/user-attachments/assets/2b89e207-9c0b-402a-a32a-96a352b8c4c3)

## Admin Dashboard Template manager:

![image](https://github.com/user-attachments/assets/3d1fb893-e5d8-496b-876f-3795cac4467d)
![image](https://github.com/user-attachments/assets/1ec8b6e2-483d-4688-8f09-277992ad349d)

## Admin Dashboard
![image](https://github.com/user-attachments/assets/33315b95-ded1-4072-bd86-fba57fa458ac)

## Questionare
![image](https://github.com/user-attachments/assets/407283b2-52c3-496e-999f-4f6e3cf68b7b)

