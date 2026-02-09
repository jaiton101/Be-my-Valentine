<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
  <title>Be My Valentine 💘</title>  
  
  <style>  
    body {  
      margin: 0;  
      height: 100vh;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      background: linear-gradient(135deg, #ffdde1, #ee9ca7);  
      font-family: 'Arial Rounded MT Bold', Arial, sans-serif;  
    }  
  
    .container {  
      text-align: center;  
      background: white;  
      padding: 30px;  
      border-radius: 20px;  
      box-shadow: 0 20px 40px rgba(0,0,0,0.2);  
      max-width: 350px;  
      width: 90%;  
    }  
  
    h1 {  
      color: #e6005c;  
      margin-bottom: 20px;  
    }  
  
    img {  
      width: 100%;  
      max-height: 220px;  
      object-fit: contain;  
      margin-bottom: 20px;  
    }  
  
    .buttons {  
      position: relative;  
      height: 80px;  
    }  
  
    button {  
      padding: 12px 24px;  
      font-size: 18px;  
      border: none;  
      border-radius: 12px;  
      cursor: pointer;  
      transition: transform 0.2s ease;  
    }  
  
    #yesBtn {  
      background-color: #ff4d88;  
      color: white;  
      margin-right: 10px;  
    }  
  
    #yesBtn:hover {  
      transform: scale(1.1);  
    }  
  
    #noBtn {  
      background-color: #ccc;  
      color: #333;  
      position: absolute;  
      right: 0;  
      top: 0;  
    }  
  </style>  
</head>  
<body>  
  
  <div class="container">  
    <h1>Will you be my Valentine? 💖</h1>  
  
    <!-- Initial beggy-eyes GIF -->  
    <img   
      id="gif"  
      src="https://media.giphy.com/media/ROF8OQvDmxytW/giphy.gif"  
      alt="Puppy eyes"  
    />  
  
    <div class="buttons">  
      <button id="yesBtn">Yes 💘</button>  
      <button id="noBtn">No</button>  
    </div>  
  </div>  
  
  <script>  
    const noBtn = document.getElementById("noBtn");  
    const yesBtn = document.getElementById("yesBtn");  
    const gif = document.getElementById("gif");  
  
    // Make NO button dodge the cursor  
    function moveNoButton() {  
      const container = document.querySelector(".container");  
      const maxX = container.clientWidth - noBtn.offsetWidth;  
      const maxY = container.clientHeight - noBtn.offsetHeight;  
  
      const randomX = Math.random() * maxX;  
      const randomY = Math.random() * maxY;  
  
      noBtn.style.left = randomX + "px";  
      noBtn.style.top = randomY + "px";  
    }  
  
    noBtn.addEventListener("mouseenter", moveNoButton);  
    noBtn.addEventListener("touchstart", moveNoButton);  
  
    // YES button behavior  
    yesBtn.addEventListener("click", () => {  
      document.querySelector("h1").innerText = "YAY!!! 💕🥰";  
  
      gif.src =  
        "https://media.giphy.com/media/26ufdipQqU2lhNA4g/giphy.gif";  
  
      yesBtn.disabled = true;  
      noBtn.style.display = "none";  
    });  
  </script>  
  
</body>  
</html>  
