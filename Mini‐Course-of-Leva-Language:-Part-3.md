* Now I will show the functions that are built into the language:
* `title` - Program title
* `varSupport` - What will be supported
* `favicon` - Program icon
* `loadStyle` - Loads a style from a CSS file
* Here is an example notepad code:
```
cinsrto saveText = %*_text_*%;
cinsrto saveData = %*_save_*%;

function all{
  defaultFont("system");
  SAVECONNECT
}

function main{
  varSupport = titleVault, uiVault, guiVault;
  title("Notepad");
  design(uiVault, guiVault);
  editTemplate("" save-text:"editTemplate");
  defaultFont("system" default-box:all);
  SAVECONNECT
}
```
* Example program "Hello, world!":
```
cinsrto varTor = lit-10;

function *VAR-TOR*{
  varSupport = titleVault;
  title("Hello, World!");
  msgBox("Hello, World!");
}
```
* This is the end, there will be a new part soon
* Enjoy and experiment!