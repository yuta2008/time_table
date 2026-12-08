# Ex04 Time Table

**Date:** 03-12-2026

## AIM:
To write an HTML webpage to display the student slot timetable.

## ALGORITHM:

### STEP 1
Create a Django admin interface.

### STEP 2
Create a static folder and insert the HTML code.

### STEP 3
Create a simple HTML page named `timetable.html` in it.

### STEP 4
Add a header showing the title using the heading tag.

### STEP 5
Add the timetable using the table tag.

### STEP 6
Execute the program using the runserver command.

## PROGRAM:
```html

<!DOCTYPE html>
<html>
<head>
    <title>Saveetha JEEVAN Slot Timetable</title>

    <style>
        * {
            box-sizing: border-box;
        }

       body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f1f4fa;
    zoom: 75%;
}
        /* College Banner */
        .banner {
            width: 100%;
            background: white;
        }

        .banner {
    width: 75%;
    margin: auto;
    background: white;
}

.banner img {
    width: 100%;
    height: 100px;
    object-fit: contain;
    display: block;
}
        /* Header */
        header {
    background: #193b87;
    color: white;
    text-align: center;
    padding: 8px;
}

header h1 {
    margin: 0;
    font-size: 22px;
}

header p {
    margin: 4px 0 0;
    font-size: 14px;
}        /* Timetable Container */
        .container {
            width: 95%;
            margin: 20px auto;
            overflow-x: auto;
            background: white;
            padding: 15px;
            border-radius: 8px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: center;
            background: white;
        }

        th {
            background: #193b87;
            color: white;
            padding: 16px;
        }

        td {
            padding: 16px;
            border: 1px solid #ddd;
        }

        tr:nth-child(even) {
            background: #eaf1ff;
        }

        tr:hover {
            background: #d5e4ff;
        }

        .break {
            background: #aa4848;
            color: white;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <!-- COLLEGE IMAGE -->
    <div class="banner">
    <img src="Saveetha.jpeg"
         alt="Saveetha Engineering College">
    </div>
    <!-- HEADER -->
    <header>
        <h1>STUDENT SLOT TIMETABLE</h1>
        <p>Saveetha Engineering College</p>
    </header>

    <!-- TIMETABLE -->
    <div class="container">

        <h2>Weekly Class Timetable</h2>

        <table>
            <tr>
                <th>Day</th>
                <th>Slot 1</th>
                <th>Slot 2</th>
                <th>Slot 3</th>
                <th>Break</th>
                <th>Slot 4</th>
                <th>Slot 5</th>
            </tr>

            <tr>
                <td>Monday</td>
                <td>Cryptography</td>
                <td>Web</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Free Class</td>
            </tr>

            <tr>
                <td>Tuesday</td>
                <td>Cryptography</td>
                <td>Web</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Web</td>
                <td>Introduction to Machine Learning</td>
            </tr>

            <tr>
                <td>Wednesday</td>
                <td>Cryptography</td>
                <td>Reasoning Ability</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Introduction to Machine Learning</td>
            </tr>

            <tr>
                <td>Thursday</td>
                <td>Cryptography</td>
                <td>Reasoning Ability</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Introduction to Machine Learning</td>
                <td>Free Class</td>
            </tr>

            <tr>
                <td>Friday</td>
                <td>Cryptography</td>
                <td>Free Class</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Introduction to Machine Learning</td>
            </tr>

            <tr>
                <td>Saturday</td>
                <td>Web</td>
                <td>Reasoning Abilit</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Free Class</td>
            </tr>

        </table>

    </div>

</body>
</html>

```
## OUTPUT

![Student Slot Timetable](output.png)

## RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.
