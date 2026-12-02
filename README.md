<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>تجربتي الأولى</title>
<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg,#101827,#174b58);
  color: white;
  text-align: center;
  min-height: 100vh;
  display: grid;
  place-items: center;
}
.card {
  background: #ffffff12;
  padding: 35px;
  border-radius: 25px;
  width: 80%;
  max-width: 350px;
  box-shadow: 0 10px 40px #0005;
}
h1 { color: #55e6c1; }
button {
  background: #55e6c1;
  color: #10252b;
  border: none;
  padding: 13px 25px;
  border-radius: 12px;
  font-size: 17px;
  cursor: pointer;
}
</style>
</head>
<body>
<div class="card">
  <h1>مرحباً بك 👋</h1>
  <p>هذا مشروع تجريبي من تصميم مهند.</p>
  <button onclick="showMessage()">اضغط هنا</button>
  <p id="result"></p>
</div>
<script>
function showMessage() {
  document.getElementById("result").innerText =
  "رائع! الكود يعمل بنجاح 🎉";
}
</script>
</body>
</html>
