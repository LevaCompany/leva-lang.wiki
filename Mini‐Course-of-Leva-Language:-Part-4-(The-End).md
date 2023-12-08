* This is the last part of the mini-course
* We will use Vue parts
* We need to create a file _example.vue_
* But we will also use parts of HTML
* Create a file _example.html_
* In file _example.html_ writing this:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="Content-Type" content="text/html;charset=UTF-8">
    <title>Leva Language</title>
    <link type="text/css" rel="stylesheet" href="%ll%/css/style.css">
    <link type="text/css" rel="stylesheet" href="%ll%/css/mix.css">
</head>
<body>
    <script type="text/javascript" src="%ll%/js/script.js" lang="javascript" language="javascript">
        function debugStarter(){
            var visVar = 100;
        }
    </script>
</body>
</html>
```
* What do we need now????
* You need the same thing but in a different file (_example.vue_)!
* **_BUT DON’T WRITE IT LIKE IN THE EXAMPLE.HTML FILE!_**
* Let's write this:
```
<Leva-Proceres>
 <Lang-Title>Hello, world!</Lang-Title>
 <connect href="mix.css" src="mix.css">
 <Lang-Body>
  <Lang-Boxing>
   <messageBox>
    <text>Hello, world!</text>
    <Buttons-Box>
     
    </Buttons-Box>
   </messageBox>
   <pause>
  </Lang-Boxing>
 </Lang-Body>
</Leva-Proceres>
```
* Now we need it to be combined with file _example.lela_
* Well, that's all...