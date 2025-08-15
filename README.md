# Oasis-infobyte-internship-task-3
Task3
//code
<!DOCTYPE html>
<html>
<head>
  <title>Temperature Converter</title>
  <style>
    body { font-family: Arial, sans-serif; }
h1 {
    color: #333;
  text-align: center;
}
    label { display: block; margin-left: 30px; }
input, select, button { display: block; margin-left: 20px; margin: 5px 0; }
button { background-color: blue; color: white; padding: 5px 10px; border: none; }
#result { margin: 15px 20px; font-weight: bold; }
  </style>
</head>
<body>
  <h1>Temperature Converter</h1>
<label for="tempInput">Temperature:</label>
  <input id="tempInput" type="text" placeholder="Enter temperature">
<label for="unitInput">Convert from:</label>
  <select id="unitInput">
    <option value="Celsius">Celsius</option>
    <option value="Fahrenheit">Fahrenheit</option>
  </select>
  <button onclick="convertTemp()">Convert</button>
 <p>Result: <span id="result"></span></p>

  <script>
   function convertTemp() {
     var inputVal = document.getElementById("tempInput").value;
   var unit = document.getElementById("unitInput").value;
     var result;
     if (unit == "Celsius") {
       result = (inputVal * 9/5) + 32;
       document.getElementById("result").innerHTML = result + " °F";
     } else {
       result = (inputVal - 32) * 5/9;
       document.getElementById("result").innerHTML = result + " °C";
     }
   }
  </script>
</body>
</html>
