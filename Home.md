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
body {
    font-family: Arial, sans-serif;
    text-align: center;
    background-color: #f4f4f9;
}

#game-board {
    display: grid;
    grid-template-columns: repeat(10, 50px);
    grid-template-rows: repeat(10, 50px);
    margin: 20px auto;
    border: 2px solid #000;
    width: 500px;
    height: 500px;
}

#game-board div {
    border: 1px solid #ddd;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 14px;
}

.hidden {
    display: none;
}
const gameBoard = document.getElementById('game-board');
const diceResult = document.getElementById('dice-result');
const playerPositionDisplay = document.getElementById('player-position');
const questionModal = document.getElementById('question-modal');
const questionText = document.getElementById('question-text');
const answerInput = document.getElementById('answer-input');
const submitAnswerButton = document.getElementById('submit-answer');

let playerPosition = 1;

// Generate the game board
for (let i = 100; i >= 1; i--) {
    const square = document.createElement('div');
    square.textContent = i;
    gameBoard.appendChild(square);
}

// Dice roll logic
document.getElementById('roll-dice').addEventListener('click', () => {
    const roll = Math.floor(Math.random() * 6) + 1;
    diceResult.textContent = roll;
    playerPosition += roll;
    if (playerPosition > 100) playerPosition = 100;
    playerPositionDisplay.textContent = playerPosition;

    // Trigger a question if on a "slope problem" square
    if ([3, 7, 15, 22, 37].includes(playerPosition)) {
        showQuestion();
    }
});

// Show slope question
function showQuestion() {
    questionModal.classList.remove('hidden');
    questionText.textContent = "Find the slope of the line passing through points (2, 3) and (5, 7).";
}

// Submit answer logic
submitAnswerButton.addEventListener('click', () => {
    const answer = answerInput.value;
    if (answer === "4/3") { // Example correct answer
        alert("Correct!");
    } else {
        alert("Incorrect. Try again!");
        playerPosition -= diceResult.textContent; // Move back
    }
    questionModal.classList.add('hidden');
    answerInput.value = "";
});

