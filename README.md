# online-pro-code-editor
<!DOCTYPE html>
<html>
<head>
<title>Pro Online Code Editor</title>

<style>

body{
font-family:Arial;
background:#0f172a;
color:white;
text-align:center;
}

h1{
color:#22c55e;
}

.container{
display:flex;
justify-content:center;
gap:20px;
margin-top:20px;
flex-wrap:wrap;
}

.editor{
display:flex;
flex-direction:column;
}

textarea{
width:300px;
height:200px;
background:#1e293b;
color:white;
border:none;
padding:10px;
font-family:monospace;
font-size:14px;
border-radius:5px;
}

button{
padding:10px 20px;
background:#22c55e;
color:white;
border:none;
margin-top:20px;
cursor:pointer;
border-radius:5px;
font-size:16px;
}

iframe{
width:90%;
height:300px;
margin-top:20px;
background:white;
border-radius:5px;
border:none;
}

</style>

</head>

<body>

<h1>⚡ Pro Online Code Editor</h1>

<div class="container">

<div class="editor">
<h3>HTML</h3>
<textarea id="htmlCode"><h1>Hello World</h1></textarea>
</div>

<div class="editor">
<h3>CSS</h3>
<textarea id="cssCode">h1{color:red;}</textarea>
</div>

<div class="editor">
<h3>JavaScript</h3>
<textarea id="jsCode">console.log("Hello");</textarea>
</div>

</div>

<button onclick="runCode()">Run Code</button>

<br><br>

<iframe id="output"></iframe>

<script>

function runCode(){

let html=document.getElementById("htmlCode").value;
let css=document.getElementById("cssCode").value;
let js=document.getElementById("jsCode").value;

let output=document.getElementById("output").contentWindow.document;

output.open();

output.write(
html +
"<style>"+css+"</style>" +
"<script>"+js+"<\/script>"
);

output.close();

}

</script>

</body>
</html>
