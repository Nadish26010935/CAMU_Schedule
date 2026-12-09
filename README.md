# Ex08 CAMU Schedule using Bootstrap
## Date:09-12-26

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
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Class Schedule | My CAMU</title>
  <style>
    :root {
      color-scheme: light;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      color: #202b3c;
      background: #f7f8fa;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
    }

    main {
      width: min(100% - 32px, 1100px);
      margin: 48px auto;
    }

    header {
      margin-bottom: 24px;
    }

    .brand {
      margin: 0 0 8px;
      color: #64748b;
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    h1 {
      margin: 0;
      font-size: clamp(1.6rem, 4vw, 2rem);
      font-weight: 650;
    }

    .subtitle {
      margin: 6px 0 0;
      color: #64748b;
    }

    .table-scroll {
      overflow-x: auto;
      border: 1px solid #e3e7ed;
      border-radius: 10px;
      background: #fff;
    }

    table {
      width: 100%;
      min-width: 760px;
      border-collapse: collapse;
      text-align: left;
    }

    th,
    td {
      padding: 14px 16px;
      border-bottom: 1px solid #edf0f3;
      vertical-align: middle;
    }

    thead th {
      background: #fafbfc;
      color: #64748b;
      font-size: 0.78rem;
      font-weight: 650;
      text-transform: uppercase;
    }

    tbody th {
      width: 130px;
      color: #64748b;
      font-size: 0.85rem;
      font-weight: 550;
      white-space: nowrap;
    }

    tbody tr:last-child th,
    tbody tr:last-child td {
      border-bottom: 0;
    }

    .class-name {
      display: block;
      font-weight: 600;
    }

    .room {
      display: block;
      margin-top: 3px;
      color: #7a8798;
      font-size: 0.8rem;
    }

    .lunch {
      background: #fafbfc;
      color: #7a8798;
      text-align: center;
    }

    footer {
      margin-top: 18px;
      color: #8792a2;
      font-size: 0.8rem;
      text-align: center;
    }

    @media (max-width: 600px) {
      main {
        margin: 32px auto;
      }

      th,
      td {
        padding: 12px;
      }
    }
  </style>
</head>
<body>
  <main>
    <header>
      <p class="brand">My CAMU</p>
      <h1>Class schedule</h1>
      <p class="subtitle">Your weekly timetable</p>
    </header>

    <div class="table-scroll" role="region" aria-label="Weekly timetable" tabindex="0">
      <table>
        <thead>
          <tr>
            <th scope="col">Time</th>
            <th scope="col">Monday</th>
            <th scope="col">Tuesday</th>
            <th scope="col">Wednesday</th>
            <th scope="col">Thursday</th>
            <th scope="col">Friday</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">9:00 – 10:00</th>
            <td><span class="class-name">Mathematics</span><span class="room">Room 201</span></td>
            <td><span class="class-name">Physics</span><span class="room">Room 105</span></td>
            <td><span class="class-name">Mathematics</span><span class="room">Room 201</span></td>
            <td><span class="class-name">Chemistry</span><span class="room">Lab 2</span></td>
            <td><span class="class-name">English</span><span class="room">Room 110</span></td>
          </tr>
          <tr>
            <th scope="row">10:15 – 11:15</th>
            <td><span class="class-name">Physics</span><span class="room">Room 105</span></td>
            <td><span class="class-name">Computer Science</span><span class="room">Lab 1</span></td>
            <td><span class="class-name">English</span><span class="room">Room 110</span></td>
            <td><span class="class-name">Mathematics</span><span class="room">Room 201</span></td>
            <td><span class="class-name">Computer Science</span><span class="room">Lab 1</span></td>
          </tr>
          <tr>
            <th scope="row">11:30 – 12:30</th>
            <td><span class="class-name">Computer Science</span><span class="room">Lab 1</span></td>
            <td><span class="class-name">Chemistry</span><span class="room">Lab 2</span></td>
            <td><span class="class-name">Physics</span><span class="room">Room 105</span></td>
            <td><span class="class-name">English</span><span class="room">Room 110</span></td>
            <td><span class="class-name">Mathematics</span><span class="room">Room 201</span></td>
          </tr>
          <tr>
            <th scope="row">12:30 – 1:30</th>
            <td class="lunch" colspan="5">Lunch break</td>
          </tr>
          <tr>
            <th scope="row">1:30 – 2:30</th>
            <td><span class="class-name">Chemistry</span><span class="room">Lab 2</span></td>
            <td><span class="class-name">Mathematics</span><span class="room">Room 201</span></td>
            <td><span class="class-name">Computer Science</span><span class="room">Lab 1</span></td>
            <td><span class="class-name">Physics</span><span class="room">Room 105</span></td>
            <td><span class="class-name">Project Work</span><span class="room">Room 204</span></td>
          </tr>
          <tr>
            <th scope="row">2:45 – 3:45</th>
            <td><span class="class-name">English</span><span class="room">Room 110</span></td>
            <td><span class="class-name">Project Work</span><span class="room">Room 204</span></td>
            <td><span class="class-name">Chemistry</span><span class="room">Lab 2</span></td>
            <td><span class="class-name">Computer Science</span><span class="room">Lab 1</span></td>
            <td><span class="class-name">Physics</span><span class="room">Room 105</span></td>
          </tr>
        </tbody>
      </table>
    </div>

    <footer>&copy; {% now "Y" %} My CAMU</footer>
  </main>
</body>
</html>
>
```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
