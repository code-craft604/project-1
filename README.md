<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Number Guessing Game</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 400px; margin: 60px auto; text-align: center; }
    input { padding: 8px; width: 80px; font-size: 1rem; }
    button { padding: 8px 14px; font-size: 1rem; cursor: pointer; }
  </style>
</head>
<body>
  <h1>Guess a Number (1–10)</h1>
  <input id="guessInput" type="number" min="1" max="10" />
  <button onclick="checkGuess()">Guess</button>
  <p id="message"></p>

  <script>
    let secret = Math.floor(Math.random() * 10) + 1;
    let tries = 0;

    function checkGuess() {
      const guess = Number(document.getElementById("guessInput").value);
      const msg = document.getElementById("message");
      if (!guess || guess < 1 || guess > 10) {
        msg.textContent = "Enter a number from 1 to 10.";
        return;
      }
      tries++;
      if (guess < secret) msg.textContent = "Too low!";
      else if (guess > secret) msg.textContent = "Too high!";
      else {
        msg.textContent = `You got it in ${tries} tries! New number picked.`;
        secret = Math.floor(Math.random() * 10) + 1;
        tries = 0;
      }
    }
  </script>
</body>
</html>

  
