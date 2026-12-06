# Ex04 Time Table
# Date: 6/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
'''
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rithicka B - Timetable</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: #f5f5f5;
    padding: 15px;
}

.container {
    max-width: 1200px;
    margin: auto;
    background: white;
    padding: 15px;
}

.logo {
    display: block;
    width: 300px;
    height: 90px;
    object-fit: contain;
    margin: auto;
}

h2, h3 {
    text-align: center;
    color: #174b78;
}

.details {
    text-align: center;
    font-weight: bold;
    line-height: 1.8;
}

.table-wrap {
    overflow-x: auto;
}

table {
    width: 100%;
    min-width: 850px;
    border-collapse: collapse;
}

th, td {
    border: 2px solid #287b75;
    padding: 12px 6px;
    text-align: center;
    font-weight: bold;
    font-size: 13px;
}

th {
    background: #f5d600;
}

.time {
    background: #f5d600;
    width: 115px;
}

td {
    background: #20bdb9;
}

.free {
    background: #27c7c3;
}

.subjects {
    width: 80%;
    min-width: 550px;
    margin: auto;
}

.subjects th {
    background: #ddd;
}

.subjects td {
    background: white;
    color: black;
}

@media print {
    body { background: white; }
    .container { padding: 5px; }
}
</style>
</head>

<body>
<div class="container">

<!-- LOGO: Keep logo.png in the same folder as index.html -->
<img src="logo.png" class="logo" alt="Saveetha Logo">

<h2>SAVEETHA ENGINEERING COLLEGE</h2>

<div class="details">
STUDENT NAME: RITHICKA B<br>
REGISTER NUMBER: 26915841
</div>

<h3>SLOT TIME TABLE</h3>

<div class="table-wrap">
<table>
<tr>
<th class="time">Day / Time</th>
<th>Monday</th>
<th>Tuesday</th>
<th>Wednesday</th>
<th>Thursday</th>
<th>Friday</th>
<th>Saturday</th>
</tr>

<tr>
<th class="time">8:00 - 9:30</th>
<td>WEB</td>
<td>WEB</td>
<td>DIGITAL</td>
<td>PYTHON</td>
<td class="free">FREE SLOT</td>
<td>PYTHON</td>
</tr>

<tr>
<th class="time">9:30 - 11:15</th>
<td>PYTHON<br>(9:45 - 11:15)</td>
<td class="free">FREE SLOT</td>
<td class="free">FREE SLOT</td>
<td>JAPANESE</td>
<td class="free">FREE SLOT</td>
<td>CDS</td>
</tr>

<tr>
<th class="time">11:15 - 1:15</th>
<td colspan="6">BREAK</td>
</tr>

<tr>
<th class="time">1:15 - 2:45</th>
<td class="free">FREE SLOT</td>
<td>DIGITAL</td>
<td class="free">FREE SLOT</td>
<td>MATHS</td>
<td class="free">FREE SLOT</td>
<td>WEB</td>
</tr>

<tr>
<th class="time">3:00 - 4:30</th>
<td class="free">FREE SLOT</td>
<td class="free">FREE SLOT</td>
<td>MATHS</td>
<td>BEEE</td>
<td class="free">FREE SLOT</td>
<td>JAPANESE</td>
</tr>
</table>
</div>

<h3>SUBJECT DETAILS</h3>

<div class="table-wrap">
<table class="subjects">
<tr>
<th>S.No.</th>
<th>Subject Code</th>
<th>Subject Name</th>
</tr>

<tr>
<td>1</td>
<td>260CS3414</td>
<td>Fundamental Web Applications</td>
</tr>

<tr>
<td>2</td>
<td>260DJ080</td>
<td>Python Programming</td>
</tr>

<tr>
<td>3</td>
<td>260DE404</td>
<td>Digital Electronics</td>
</tr>

<tr>
<td>4</td>
<td>260JAP190</td>
<td>Japanese Learning</td>
</tr>

<tr>
<td>5</td>
<td>19MA201</td>
<td>Calculus Matrix Algebra</td>
</tr>

<tr>
<td>6</td>
<td>19EE305</td>
<td>Basic Electrical Engineering</td>
</tr>

<tr>
<td>7</td>
<td>260DJ048</td>
<td>Career Development Skills</td>
</tr>
</table>
</div>

</div>
</body>
</html>

'''
# OUTPUT
![alt text](<Screenshot 2026-12-06 211535.png>)


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
