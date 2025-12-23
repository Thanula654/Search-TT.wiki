
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>TT Search Engine</title>
    <music src="mus/Alias - Anno Domini Beats.mp3" autoplay loop></music>
  <style>
    body {

      font-family: Arial, sans-serif;
      text-align: center;
      height: 100vh;
      margin: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      animation: gradientBackground 5s infinite;
      background: linear-gradient(-45deg, #0effeb, #73f5cc, #4ade80, #facc15);
      background-size: 400% 400%;
    }

    h5 {
      color:#e50808
    }

    h1 {
      font-size: 60px;
      background: linear-gradient(90deg, #4285F4, #EA4335, #FBBC05, #34A853, #2915dc);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      font-weight: bold;
      margin-bottom: 30px;
    }

    h6 {
      color:#e116b8
    }

    .search-box {
      background:linear-gradient(90deg, #4285F4, #EA4335, #FBBC05, #34A853);
      animation: a 1s linear infinite;
      padding: 10px;
      border-radius: 50px;
      display: flex;
      align-items: center;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
      transition: 0.3s;
    }

    .search-box:hover {
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
    }

    input[type="text"] {
      width: 400px;
      padding: 10px;
      font-size: 16px;
      border: none;
      outline: none;
      border-radius: 50px;
    }

    .you {
      background: #eee644;
      border: none;
      padding: 10px 20px;
      color: rgb(10, 10, 243);
      font-size: 10px;
      border-radius: 30px;
      cursor: pointer;
      transition: 0.1s;
    }

    button {
      background: #0947e4;
      border: none;
      padding: 10px 20px;
      color: rgb(231, 237, 238);
      font-size: 16px;
      border-radius: 50px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #679aec;
    }

    footer {
      position: fixed;
      bottom: 10px;
      color: #2a15e8;
      font-size: 14px;
    }

    .b {
      margin: 2mm;
      color: #000;
      background: linear-gradient(135deg, #e50808, #e99815, #ece806, #09e517, #3509e4, #8c0bd7, #e80ae4);
    }
    h1 {
      animation: float 6s ease-in-out infinite;
    }
    .b {
      animation: glow 3s ease-in-out infinite alternate-reverse;
    }
    @keyframes float 
    {from{transform: translateY(0px)}50%
    {transform: translateY(-20px);}to {transform: translateY(0px)}}

    @keyframes glow {
      from {filter: brightness(1)}to{filter: brightness(1.6)}to{filter: drop-shadow(1);}}

    @keyframes gradientBackground {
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
  </style>
</head>
<body>
  <a href="https://www.youtube.com/@jagathranjeewa4438"><button class="you">Thanula Thasmitha Creation</button></a>
  <h6>Vertion 11.2.6</h6>
  <h1>TT Search</h1>
  
  <form action="https://www.google.com/search" method="get" class="search-box">
    <input type="text" name="q" placeholder="Search anything..." required>
    <button type="submit">Search</button>
  </form>

  <a href="TT TAG.html"><h6>next page</h6></a>
  <a href="a.html"><button>Other things</button></a>
  <a href="https://chatgpt.com/"><button class="b">Ask from Chat GPT</button></a>
  <footer>Made by Thanula Thasmitha</footer>

  
</body>
</html>