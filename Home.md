Welcome to the Student-App wiki!
To view, edit or run this Angular Application you may use the command (git clone).
When running the code, for it to work you must be in the correct directory. AngularStud is the correct directory to run the code. Use (ng serve) to run the application. You will be given the localhost:4200 to use in browser. Also you must have the server running. So in the backend directory you must start the server. To do this, in cmd you type (cd Backend) enter. Then type node server.js. This should start the server on localhost:8081. Thats how to run the application.

How this app came about?
For the module Data Representation & Querying we were asked to make an angular mean application that could be updated/edited or deleted. We also had to connect a mongo database to store the data, for this i used mlab. I chose to do this app as a Student-Info database. Basically you type in Name, college, Course and year of study. These details will then be stored in the database and should be shown in mlab.

Why Student info DB?
I chose to do this as it ties in with our Data Centric Assignment where it involves a student database on Wamp. I didnt want to complicate things either. 

What does the Application do ?
So when you run the application, you are presented with a home page. There are 3 Tabs across the toolbar, Add Students allows you to enter details that will be added to the mlab db and the Student Details. This is another tab on the homepage which will show the students that have been added to the db. You can edit and delete the student also. I created a colleges of ireland component to reach the minimum requirement for the app which shows the popular colleges around ireland and provides links to the college homepages.

Enjoy the App!