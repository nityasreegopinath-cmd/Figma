# Ex09 Event Registration Web Application
## Date: 08.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
Home Page

index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="logo" src="img/logo-1.png" />
<img class="sportsapp" src="img/sportsapp-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >Login</div>
<div class="div" ></div>
<div class="text-wrapper-2" >Sign in</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-3" >Sports Event Day</div></div>
</body>
</html>

global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-BoldItalic", "weight": "700", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-BoldItalic";
  src: local("Inter-BoldItalic");
}

style.css

.android-medium {
  background-color: #f5ba80;
  width: 100%;
  min-width: 2103.38px;
  min-height: 2338.61px;
  position: relative;
}

.android-medium .logo {
  position: absolute;
  top: 40px;
  left: 57px;
  width: 1988px;
  height: 299px;
  transform: rotate(0.11deg);
  aspect-ratio: 6.65;
  object-fit: cover;
}

.android-medium .sportsapp {
  position: absolute;
  top: 531px;
  left: 135px;
  width: 914px;
  height: 1623px;
  transform: rotate(0.11deg);
  aspect-ratio: 0.56;
  object-fit: cover;
}

.android-medium .rectangle {
  top: 1190px;
  left: 1297px;
  width: 528px;
  height: 215px;
  background-color: #eabfbf;
  position: absolute;
  transform: rotate(0.11deg);
}

.android-medium .text-wrapper {
  position: absolute;
  top: 1229px;
  left: 1434px;
  transform: rotate(0.11deg);
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .div {
  top: 1476px;
  left: 1299px;
  width: 525px;
  height: 217px;
  background-color: #f1c9c9;
  position: absolute;
  transform: rotate(0.11deg);
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 1527px;
  left: 1405px;
  transform: rotate(0.11deg);
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-2 {
  top: 1045px;
  left: 1203px;
  width: 28px;
  height: 800px;
  background-color: #d9d9d9;
  position: absolute;
  transform: rotate(0.11deg);
}

.android-medium .rectangle-3 {
  top: 1828px;
  left: 1216px;
  width: 703px;
  height: 25px;
  background-color: #d9d9d9;
  position: absolute;
  transform: rotate(0.11deg);
}

.android-medium .rectangle-4 {
  top: 1046px;
  left: 1217px;
  width: 709px;
  height: 28px;
  background-color: #d9d9d9;
  position: absolute;
  transform: rotate(0.11deg);
}

.android-medium .rectangle-5 {
  top: 1074px;
  left: 1904px;
  width: 22px;
  height: 767px;
  background-color: #d9d9d9;
  position: absolute;
  transform: rotate(0.11deg);
}

.android-medium .rectangle-6 {
  top: 717px;
  left: 1158px;
  width: 864px;
  height: 213px;
  background-color: #e15656;
  position: absolute;
  transform: rotate(0.11deg);
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 766px;
  left: 1186px;
  transform: rotate(0.11deg);
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #ffffff;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

Event Page

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="rectangle" ></div>
<div class="text-wrapper" >Sports Day Events</div>
<img class="img" src="img/rectangle-9.png" />
<div class="badminton-tennis" >Badminton<br/>Tennis<br/>Cricket<br/>Volleyball<br/>Throwball<br/>100 mts<br/>200 mts<br/>400 mts</div></div>
</body>
</html>

global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-BoldItalic", "weight": "700", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-BoldItalic";
  src: local("Inter-BoldItalic");
}

style.css

.android-medium {
  background-color: #d7a5a5;
  width: 100%;
  min-width: 1816px;
  min-height: 2339px;
  position: relative;
}

.android-medium .rectangle {
  position: absolute;
  top: 187px;
  left: 218px;
  width: 1380px;
  height: 275px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 267px;
  left: 477px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .img {
  position: absolute;
  top: 642px;
  left: 236px;
  width: 1344px;
  height: 1313px;
  object-fit: cover;
}

.android-medium .badminton-tennis {
  position: absolute;
  top: 858px;
  left: 333px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #f6e5e5;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

Registration Page

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="rectangle" ></div>
<div class="text-wrapper" >Event Registration Form</div>
<div class="div" >Name</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Age</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >Gender</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-4" >Register Number</div>
<div class="text-wrapper-5" >Department</div>
<div class="text-wrapper-6" >Mobile No.</div>
<div class="text-wrapper-7" >Email ID</div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="rectangle-8" ></div>
<div class="rectangle-9" ></div>
<div class="text-wrapper-8" >CLICK HERE TO REGISTER!</div></div>
</body>
</html>

```
## OUTPUT:
<img width="1242" height="545" alt="image" src="https://github.com/user-attachments/assets/5b0c6126-be89-444d-83c1-12ace78ad4b7" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
