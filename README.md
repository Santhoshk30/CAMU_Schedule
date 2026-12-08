# Ex08 CAMU Schedule using Bootstrap
## Date:8-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
<head>
<title>Slot Timetable</title>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
<h3>SLOT TIME TABLE-SANTHOSH K(26016599)</h3>
<table class="table">
<tr class="danger">
<th>Day/Time</th>
<th>Monday</th>
<th>Tuesday</th>
<th>Wednesday</th>
<th>Thursday</th>
<th>Friday</th>
<th>Saturday</th>
</tr>
<tr class="warning">
<th>8-9:30</th>
<td>CDS</td>
<td>Python Programming</td>
<td>FREE SLOT</td>
<td>Communicative English</td>
<td>Statistics and numerical methods</td>
<td>FREE SLOT</td>
</tr>
<tr class="success">
<th>9:30-11:15</th>
<td>B.EEE</td>
<td>Fundamentals of Web Application Development</td>
<td>FREE SLOT</td>
<td>Statistics and numerical methods</td>
<td>Fundamentals of Web Application Development</td>
<td>Digital Electronics</td>
</tr>
<tr class="active">
<th>12-1</th>
<td colspan="6">L U N C H</td>
</tr>
<tr class="warning">
<th>1:15-2:45</th>
<td>Fundamentals of Web Application Development</td>
<td>Digital Electronics</td>
<td>Python Programming</td>
<td>Japanese N5</td>
<td>Japanese N5</td>
<td>Communicative English</td>
</tr>
<tr class="success">
<th>3:00-4:30</th>
<td>Python Programming</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
</tr>
</table>

<table class="table">
<tr class="danger">
<th>S. No.</th>
<th>Subject Code</th>
<th>Subject Name</th>
</tr>
<tr class="warning">
<td>1.</td>
<td>19AI414</td>
<td>Fundamentals of Web Application Development (FWAD)</td>
</tr>
<tr class="success">
<td>2.</td>
<td>19MA211</td>
<td>Statistics and numerical methods</td>
</tr>
<tr class="warning">
<td>3.</td>
<td>19EY708</td>
<td>Career Development Skills(CDS)</td>
</tr>
<tr class="success">
<td>4.</td>
<td>19AI301</td>
<td>Python Programming(PY PROGRAM)</td>
</tr>
<tr class="warning">
<td>5.</td>
<td>19EE305</td>
<td>Basic Electrical, Electronics and Measurement Engineering(BEEME)</td>
</tr>
<tr class="success">
<td>6.</td>
<td>19EN101</td>
<td>Communicative English(CE)</td>
</tr>
<tr class="warning">
<td>7.</td>
<td>19EE404</td>
<td>Digital Electronics</td>
</tr>
<tr class="success">
<td>8.</td>
<td>19GE624</td>
<td>Japanese N5</td>
</tr>
</table>
</body>
</html>
```


## OUTPUT:
![alt text](<Screenshot (60).png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
