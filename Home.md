<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Slopes and Ladders</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Slopes and Ladders</h1>
    <p>Roll the dice, solve slope problems, and climb to the top!</p>
    <div id="game-board"></div>
    <button id="roll-dice">Roll Dice</button>
    <p>Dice Roll: <span id="dice-result">-</span></p>
    <p>Player Position: <span id="player-position">1</span></p>
    <div id="question-modal" class="hidden">
        <p id="question-text"></p>
        <input type="text" id="answer-input" placeholder="Enter your answer">
        <button id="submit-answer">Submit Answer</button>
    </div>
    <script src="script.js"></script>
</body>
</html>

