<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <title>Chúc mừng sinh nhật Chị Phượng</title>
    <style>
      body {
        margin: 0;
        padding: 0;
        height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
        background: linear-gradient(270deg, #ff6ec4, #7873f5, #4ade80);
        background-size: 600% 600%;
        animation: gradientBG 15s ease infinite;
        overflow: hidden;
        font-family: "Comic Sans MS", cursive, sans-serif;
      }

      @keyframes gradientBG {
        0% {
          background-position: 0% 50%;
        }
        50% {
          background-position: 100% 50%;
        }
        100% {
          background-position: 0% 50%;
        }
      }

      h1 {
        font-size: 3em;
        color: #fff;
        text-shadow: 0 0 10px #ff0, 0 0 20px #f0f, 0 0 30px #0ff;
        animation: glow 2s infinite alternate;
        text-align: center;
      }

      @keyframes glow {
        from {
          text-shadow: 0 0 10px #ff0;
        }
        to {
          text-shadow: 0 0 30px #f0f, 0 0 50px #0ff;
        }
      }

      p {
        font-size: 1.5em;
        color: #fff;
        text-align: center;
        margin-top: 20px;
        animation: fadeIn 3s ease-in-out infinite alternate;
      }

      @keyframes fadeIn {
        from {
          opacity: 0.5;
        }
        to {
          opacity: 1;
        }
      }

      .balloon {
        position: absolute;
        bottom: -150px;
        width: 60px;
        height: 80px;
        background: radial-gradient(circle at 30% 30%, #ff69b4, #c71585);
        border-radius: 50% 50% 50% 50%;
        animation: float 10s infinite ease-in-out;
      }

      .balloon:before {
        content: "";
        position: absolute;
        bottom: -20px;
        left: 50%;
        width: 2px;
        height: 20px;
        background: #333;
      }

      @keyframes float {
        0% {
          transform: translateY(0) rotate(0deg);
        }
        50% {
          transform: translateY(-600px) rotate(10deg);
        }
        100% {
          transform: translateY(0) rotate(-10deg);
        }
      }

      .firework {
        position: absolute;
        width: 5px;
        height: 5px;
        background: #fff;
        border-radius: 50%;
        animation: explode 1.5s infinite;
      }

      @keyframes explode {
        0% {
          transform: scale(0);
        }
        50% {
          transform: scale(1.5);
        }
        100% {
          transform: scale(0);
        }
      }
    </style>
  </head>
  <body>
    <div>
      <h1>🎂 Chúc mừng sinh nhật Chị Phượng 🎂<br />Tuổi 31 - 08/12/1994 🎉</h1>
      <p>
        💐 Chúc chị Phượng tuổi mới xinh đẹp hơn, thành công trong công việc và
        gia đình hạnh phúc 💐
      </p>
    </div>

    <!-- Nhạc nền -->
    <audio autoplay loop>
      <source src="happy-birthday-254480.mp3" type="audio/mpeg" />
      Trình duyệt của bạn không hỗ trợ phát nhạc.
    </audio>

    <!-- Bóng bay -->
    <div class="balloon" style="left: 10%; animation-delay: 0s"></div>
    <div
      class="balloon"
      style="
        left: 30%;
        background: radial-gradient(circle at 30% 30%, #87ceeb, #4682b4);
        animation-delay: 2s;
      "
    ></div>
    <div
      class="balloon"
      style="
        left: 50%;
        background: radial-gradient(circle at 30% 30%, #ffa500, #ff4500);
        animation-delay: 4s;
      "
    ></div>
    <div
      class="balloon"
      style="
        left: 70%;
        background: radial-gradient(circle at 30% 30%, #32cd32, #006400);
        animation-delay: 6s;
      "
    ></div>

    <!-- Pháo hoa -->
    <div class="firework" style="top: 20%; left: 20%"></div>
    <div
      class="firework"
      style="top: 30%; left: 60%; animation-delay: 0.5s"
    ></div>
    <div
      class="firework"
      style="top: 50%; left: 40%; animation-delay: 1s"
    ></div>
    <div
      class="firework"
      style="top: 70%; left: 80%; animation-delay: 1.2s"
    ></div>
  </body>
</html>

