# anuchcha-contact
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Contact Anuchcha</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  background: linear-gradient(135deg,#141e30,#243b55);
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
}

.card {
  background: rgba(255,255,255,0.08);
  padding: 40px;
  border-radius: 20px;
  text-align: center;
  animation: fadeIn 1s ease;
}

.btn {
  display: block;
  margin-top: 20px;
  padding: 15px;
  border-radius: 30px;
  text-decoration: none;
  background: #06c755;
  color: white;
  transition: 0.3s;
}

.btn:hover {
  transform: scale(1.05);
}

@keyframes fadeIn {
  from {opacity:0; transform:translateY(20px);}
  to {opacity:1; transform:translateY(0);}
}
</style>
</head>

<body>

<div class="card">
  <h1>📩 แจ้งปัญหา</h1>
  <p>ติดต่อ Anuchcha</p>

  <a class="btn" href="https://line.me/ti/p/aMYXSR2zLc">
    💬 ติดต่อผ่าน LINE
  </a>
</div>

</body>
</html>
