Welcome to the testsathelper wiki!

Uses: spring-mvc-jpa-archetype

Two types of users can be created. Teachers/ Students
Teacher Registration -> Subject
Student Registration->Subject
Test Results : I will assume a limit to 10 students per test
Create Test Name , Test Date
Search Students or List All students alphabetically
Enter Score
Click Save -> Saves the Results and send eMails to all the students in that test
5.End Points post /users get /users/:userid get /users/validate -> token return post /testresults -> {name:'Test Name', subject:'English', date:'10/10/2016', results:[{userid:10, score:10}, {userId:20, score:20},{userId:30,score:5}]} get /testresults

Email: Spring Mail can be used to easily send smtp messages

UI: AngularJS can be used

Pages: 1. Registration 2. Login 3. what will student do after login ? 4. Test Result Page Add/View

Testing:

Resultful services can be tested with TestNG