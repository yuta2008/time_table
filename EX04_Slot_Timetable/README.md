\# Ex04 Time Table



\*\*Date:\*\* 03-12-2026



\## AIM:

To write an HTML webpage to display the student slot timetable.



\## ALGORITHM:



\### STEP 1

Create a Django admin interface.



\### STEP 2

Create a static folder and insert the HTML code.



\### STEP 3

Create a simple HTML page named `timetable.html` in it.



\### STEP 4

Add a header showing the title using the heading tag.



\### STEP 5

Add the timetable using the table tag.



\### STEP 6

Execute the program using the runserver command.



\## PROGRAM:



```html

<!DOCTYPE html>

<html>

<head>

&#x20;   <title>Saveetha JEEVAN Slot Timetable</title>



&#x20;   <style>

&#x20;       \* {

&#x20;           box-sizing: border-box;

&#x20;       }



&#x20;      body {

&#x20;   margin: 0;

&#x20;   font-family: Arial, sans-serif;

&#x20;   background: #f1f4fa;

&#x20;   zoom: 75%;

}

&#x20;       /\* College Banner \*/

&#x20;       .banner {

&#x20;           width: 100%;

&#x20;           background: white;

&#x20;       }



&#x20;       .banner {

&#x20;   width: 75%;

&#x20;   margin: auto;

&#x20;   background: white;

}



.banner img {

&#x20;   width: 100%;

&#x20;   height: 100px;

&#x20;   object-fit: contain;

&#x20;   display: block;

}

&#x20;       /\* Header \*/

&#x20;       header {

&#x20;   background: #193b87;

&#x20;   color: white;

&#x20;   text-align: center;

&#x20;   padding: 8px;

}



header h1 {

&#x20;   margin: 0;

&#x20;   font-size: 22px;

}



header p {

&#x20;   margin: 4px 0 0;

&#x20;   font-size: 14px;

}        /\* Timetable Container \*/

&#x20;       .container {

&#x20;           width: 95%;

&#x20;           margin: 20px auto;

&#x20;           overflow-x: auto;

&#x20;           background: white;

&#x20;           padding: 15px;

&#x20;           border-radius: 8px;

&#x20;       }



&#x20;       table {

&#x20;           width: 100%;

&#x20;           border-collapse: collapse;

&#x20;           text-align: center;

&#x20;           background: white;

&#x20;       }



&#x20;       th {

&#x20;           background: #193b87;

&#x20;           color: white;

&#x20;           padding: 16px;

&#x20;       }



&#x20;       td {

&#x20;           padding: 16px;

&#x20;           border: 1px solid #ddd;

&#x20;       }



&#x20;       tr:nth-child(even) {

&#x20;           background: #eaf1ff;

&#x20;       }



&#x20;       tr:hover {

&#x20;           background: #d5e4ff;

&#x20;       }



&#x20;       .break {

&#x20;           background: #aa4848;

&#x20;           color: white;

&#x20;           font-weight: bold;

&#x20;       }

&#x20;   </style>

</head>



<body>



&#x20;   <!-- COLLEGE IMAGE -->

&#x20;   <div class="banner">

&#x20;   <img src="Saveetha.jpeg"

&#x20;        alt="Saveetha Engineering College">

&#x20;   </div>

&#x20;   <!-- HEADER -->

&#x20;   <header>

&#x20;       <h1>STUDENT SLOT TIMETABLE</h1>

&#x20;       <p>Saveetha Engineering College</p>

&#x20;   </header>



&#x20;   <!-- TIMETABLE -->

&#x20;   <div class="container">



&#x20;       <h2>Weekly Class Timetable</h2>



&#x20;       <table>

&#x20;           <tr>

&#x20;               <th>Day</th>

&#x20;               <th>Slot 1</th>

&#x20;               <th>Slot 2</th>

&#x20;               <th>Slot 3</th>

&#x20;               <th>Break</th>

&#x20;               <th>Slot 4</th>

&#x20;               <th>Slot 5</th>

&#x20;           </tr>



&#x20;           <tr>

&#x20;               <td>Monday</td>

&#x20;               <td>Cryptography</td>

&#x20;               <td>Web</td>

&#x20;               <td>Mentor Meet</td>

&#x20;               <td class="break">Break</td>

&#x20;               <td>Free Class</td>

&#x20;               <td>Free Class</td>

&#x20;           </tr>



&#x20;           <tr>

&#x20;               <td>Tuesday</td>

&#x20;               <td>Cryptography</td>

&#x20;               <td>Web</td>

&#x20;               <td>Mentor Meet</td>

&#x20;               <td class="break">Break</td>

&#x20;               <td>Web</td>

&#x20;               <td>Introduction to Machine Learning</td>

&#x20;           </tr>



&#x20;           <tr>

&#x20;               <td>Wednesday</td>

&#x20;               <td>Cryptography</td>

&#x20;               <td>Reasoning Ability</td>

&#x20;               <td>Mentor Meet</td>

&#x20;               <td class="break">Break</td>

&#x20;               <td>Free Class</td>

&#x20;               <td>Introduction to Machine Learning</td>

&#x20;           </tr>



&#x20;           <tr>

&#x20;               <td>Thursday</td>

&#x20;               <td>Cryptography</td>

&#x20;               <td>Reasoning Ability</td>

&#x20;               <td>Mentor Meet</td>

&#x20;               <td class="break">Break</td>

&#x20;               <td>Introduction to Machine Learning</td>

&#x20;               <td>Free Class</td>

&#x20;           </tr>



&#x20;           <tr>

&#x20;               <td>Friday</td>

&#x20;               <td>Cryptography</td>

&#x20;               <td>Free Class</td>

&#x20;               <td>Mentor Meet</td>

&#x20;               <td class="break">Break</td>

&#x20;               <td>Free Class</td>

&#x20;               <td>Introduction to Machine Learning</td>

&#x20;           </tr>



&#x20;           <tr>

&#x20;               <td>Saturday</td>

&#x20;               <td>Web</td>

&#x20;               <td>Reasoning Abilit</td>

&#x20;               <td>Mentor Meet</td>

&#x20;               <td class="break">Break</td>

&#x20;               <td>Free Class</td>

&#x20;               <td>Free Class</td>

&#x20;           </tr>



&#x20;       </table>



&#x20;   </div>



</body>

</html>

```



