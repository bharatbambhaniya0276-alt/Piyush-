<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Gaming Hub</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #111;
      color: #0f0;
      text-align: center;
      padding: 40px;
    }
    h1 { font-size: 2.5em; }
    a.button {
      display: inline-block;
      margin: 10px;
      padding: 12px 25px;
      background: #0f0;
      color: #111;
      text-decoration: none;
      border-radius: 8px;
    }
    #score { font-size: 24px; margin-top: 20px; }
    button {
      padding: 12px 25px;
      font-size: 18px;
      background: #0ff;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <h1>🎮 Welcome to Gaming Hub</h1>

  <a class="button" onclick="showGallery()">🎨 Gallery</a>
  <a class="button" onclick="showGame()">🎯 Play Game</a>

  <div id="content" style="margin-top: 40px;"></div><script>
    function showGallery() {
      document.getElementById('content').innerHTML = `
        <h2>Game Gallery</h2>
        <img src="https://via.placeholder.com/200x150?text=Game+1" alt="Game 1" />
        <img src="https://via.placeholder.com/200x150?text=Game+2" alt="Game 2" />
        <img src="https://via.placeholder.com/200x150?text=Game+3" alt="Game 3" />
      `;
    }

    function showGame() {
      document.getElementById('content').innerHTML = `
        <h2>Click the Button!</h2>
        <button onclick="increaseScore()">Click Me!</button>
        <div id="score">Score: 0</div>
      `;
      window.score = 0;
    }

    function increaseScore() {
      window.score++;
      document.getElementById('score').textContent = "Score: " + window.score;
    }
  </script>
</body>
# Piyush-
