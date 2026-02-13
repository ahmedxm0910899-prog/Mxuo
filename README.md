<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>For You ❤️</title>
<style>
body {
  margin: 0;
  background: black;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  overflow: hidden;
  font-family: Arial, sans-serif;
}

.heart {
  position: relative;
  width: 200px;
  height: 200px;
  background: red;
  transform: rotate(-45deg);
  animation: beat 1s infinite;
}

.heart:before,
.heart:after {
  content: "";
  position: absolute;
  width: 200px;
  height: 200px;
  background: red;
  border-radius: 50%;
}

.heart:before {
  top: -100px;
  left: 0;
}

.heart:after {
  left: 100px;
  top: 0;
}

.text {
  position: absolute;
  color: white;
  font-size: 28px;
  transform: rotate(45deg);
  text-align: center;
  width: 200px;
  top: 70px;
}

@keyframes beat {
  0%, 100% { transform: rotate(-45deg) scale(1); }
  50% { transform: rotate(-45deg) scale(1.1); }
}
</style>
</head>
<body>

<div class="heart">
  <div class="text">I love you ❤️</div>
</div>

</body>
</html>
