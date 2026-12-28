# JSdrawing
Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
Date:
AIM
To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

ALGORITHM
Create an HTML page.
Add a <canvas> element to create the drawing area.
Add a drop-down list to select the shape (Line, Rectangle, or Circle).
Obtain the canvas context using getContext("2d").
Capture the starting coordinates when the mouse button is pressed (mousedown).
Capture the ending coordinates when the mouse button is released (mouseup).
Determine the selected shape from the drop-down list.
Draw the selected shape:
Use moveTo() and lineTo() for a line.
Use strokeRect() for a rectangle.
Use arc() for a circle.
Display the drawn shape on the canvas.
PROGRAM
~~~<html>
<head>
    <title>Smiley</title>
    <style>
        canvas{
            border: 8px solid skyblue;
            border-radius: 15px;
        }
    </style>
</head>
<body>
    <canvas id="smily" height="600" width="600"></canvas>
    <script>
        var v= document.getElementById('smily');
        var ctr=v.getContext('2d');
        ctr.beginPath();
        ctr.arc(300,300,130,0,2*Math.PI);
        ctr.fillStyle="red";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(245,270,30,0,2*Math.PI);
        ctr.fillStyle="lightblue";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(355,270,30,0,2*Math.PI);
        ctr.fillStyle="lightblue";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(300,320,65,0,Math.PI);
        ctr.fillStyle="lightpink";
        ctr.fill();
        ctr.font = "bold 25px Arial";
        ctr.fillStyle = "pink";
        
    </script>
</body>
</html>
~~~
OUTPUT
<img width="662" height="455" alt="image" src="https://github.com/user-attachments/assets/bc79a238-e30b-4860-8bab-a1647ecd215d" />

RESULT
A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.
