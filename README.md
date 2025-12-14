<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<title>Приєднання до тесту</title>
<style>
body {
  font-family: Arial, sans-serif;
  background: #f5f6f7;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
.box {
  background: white;
  padding: 30px;
  border-radius: 8px;
  text-align: center;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}
button {
  background: #1a73e8;
  color: white;
  border: none;
  padding: 12px 20px;
  font-size: 16px;
  border-radius: 4px;
  cursor: pointer;
}
button:hover {
  background: #1558b0;
}
</style>
</head>
<body>

<div class="box">
  <h2>Приєднання до тесту</h2>
  <p>Код гри: <b>7851976</b></p>
  <button onclick="rickroll()">Приєднатися</button>
</div>

<script>
function rickroll() {
  window.location.href = "https://www.youtube.com/watch?v=dQw4w9WgXcQ";
}
</script>

</body>
</html>
