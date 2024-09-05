# How the Frontend Works
## Logout or reset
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