**INTRODUCTION:**



The objective of the Day 3 KT task is to understand and implement CRUD (Create, Read, Update, Delete) operations using Node.js and Express.js. This task helps in understanding backend development,REST APIs, routing, controllers, and testing APIs using postman



**TECHNOLOGIES USED**

• Node.js 

• Express.js

• JavaScript 

• Postman 

• Git \& GitHub 

• Visual Studio Code 



**PROJECT FOLDER STRUCTURE** 



student-crud-api 

│

├── controllers 

&nbsp;	 └── studentController.js 

├── routes

&nbsp;	 └── studentRoutes.js

├── data 

&nbsp;	└── students.js

├── server.js 

├── package.json





 **1.PROJECT INITIALIZATION**

&nbsp;• Created a Node.js project using npm init

&nbsp;• Installed Express using npm install express

&nbsp;• Created server.js as entry point 

&nbsp;

 **2.SERVER SETUP** 

&nbsp;• Imported Express 

&nbsp;• Created an Express app 

&nbsp;• Used express.json() middleware 

&nbsp;• Started server on port 3000 



 **3.ROUTES CREATION** 

&nbsp;• Created studentRoutes.js 

&nbsp;• Defined routes for GET, POST, PUT, DELETE 

&nbsp;• Used Express Router 



 **4.CONTROLLER LOGIC** 

&nbsp;• Created studentController.js 

&nbsp;• Implemented: 

&nbsp;	- getStudents 

&nbsp;	- getStudentById 

&nbsp;	- addStudent 

&nbsp;	- updateStudent 

&nbsp;	- deleteStudent 

&nbsp;• Used array-based data storage 



 **5.DATA FILE** 

&nbsp;• Created students.js 

&nbsp;• Stored student data in array format 

&nbsp;• Exported array using module.exports

