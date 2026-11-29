<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Gold Locket Quay 60s</title>
  <style>
    body {
      display: flex;
      height: 100vh;
      justify-content: center;
      align-items: center;
      background-color: #222;
      margin: 0;
    }
    .locket {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      background: linear-gradient(135deg, #ffd700, #b8860b);
      box-shadow:
      inset 0 0 10px #fff8b0,
      0 0 20px #ffd700;
      border: 3px solid #b8860b;
      animation: spin 1s linear infinite;
    }

    @keyframes spin {
      from {
        transform: rotate(0deg);
      }
      to {transform: rotate(360deg)}
    }
  </style>
</head>
<body>
  <div class="locket"></div>

  <script>
    // Sau 60 giây, dừng hiệu ứng quay
    setTimeout(() => {
      const locket = document.querySelector('.locket');
      locket.style.animationPlayState = 'paused';
    }, 30000);
  </script>
</body>
</html>
