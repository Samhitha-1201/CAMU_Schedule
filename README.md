# Ex08 CAMU Schedule using Bootstrap
## Date:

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
###index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light d-flex flex-column min-vh-100">

  <nav class="navbar navbar-dark bg-primary py-1">
    <div class="container-fluid flex-column text-center">
      <span class="navbar-brand fw-bold m-0 py-0">Saveetha Engineering College</span>
      <span class="navbar-text py-0">CAMU Schedule</span>
    </div>
  </nav>

  <main class="container my-2 flex-grow-1 small">
    <h1 class="h6 text-center mb-2">Slot Timetable - Samhitha N</h1>

    <div class="table-responsive mb-2">
      <table class="table table-sm mb-0 table-bordered table-striped table-hover align-middle text-center bg-white">
        <thead class="table-warning">
          <tr><th scope="col">Days</th><th scope="col">08.00 – 09.29 AM</th><th scope="col">09.45 – 11.14 AM</th><th scope="col">11.15 AM – 01.14 PM</th><th scope="col">01.15 – 02.44 PM</th><th scope="col">03.00 – 04.29 PM</th></tr>
        </thead>
        <tbody>
          <tr><th scope="row" class="table-warning">Monday</th><td>Fundamentals of Web Application</td><td>Python</td><td rowspan="6" class="fw-bold">BREAK</td><td>Math</td><td>No class</td></tr>
          <tr><th scope="row" class="table-warning">Tuesday</th><td>Math</td><td>BEEE</td><td>Fundamentals of Web Application</td><td>No class</td></tr>
          <tr><th scope="row" class="table-warning">Wednesday</th><td>Python</td><td>EDM</td><td>No class</td><td>CLC</td></tr>
          <tr><th scope="row" class="table-warning">Thursday</th><td>EDM</td><td>Math</td><td>BEEE</td><td>No class</td></tr>
          <tr><th scope="row" class="table-warning">Friday</th><td>BEEE</td><td>Fundamentals of Web Application</td><td>Python</td><td>Mentor Meet</td></tr>
          <tr><th scope="row" class="table-warning">Saturday</th><td>CLC</td><td>No class</td><td>EDM</td><td>No class</td></tr>
        </tbody>
      </table>
    </div>

    <div class="table-responsive">
      <table class="table table-sm mb-0 table-bordered table-striped table-hover align-middle text-center bg-white">
        <thead class="table-warning">
          <tr><th scope="col">S.No</th><th scope="col">Subject Code</th><th scope="col">Name of the Subject</th></tr>
        </thead>
        <tbody>
          <tr><th scope="row">1</th><td>19AI414</td><td>Fundamentals of Web Application Development</td></tr>
          <tr><th scope="row">2</th><td>19MA201</td><td>Mathematics</td></tr>
          <tr><th scope="row">3</th><td>19AI302</td><td>Engineering Design and Modelling</td></tr>
          <tr><th scope="row">4</th><td>19AI301</td><td>Python Programming</td></tr>
          <tr><th scope="row">5</th><td>19EE305</td><td>BEEE</td></tr>
          <tr><th scope="row">6</th><td>19CS418</td><td>CLC</td></tr>
        </tbody>
      </table>
    </div>
  </main>

  <footer class="bg-dark text-white text-center py-1 small">
    Designed by Samhitha N
  </footer>

</body>
</html>

```

## OUTPUT:

![alt text]({52F7AD49-0243-43AA-800B-A1E9B6AEB247}.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
