<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,
initial-scale=1.0">
<title>점핑 플랫폼 게임</title>
<style>
@import
url('https://fonts.googleapis.com/css2?family=Jua&display=swap');
body {
display: flex;
justify-content: center;
align-items: center;
height: 100vh;
margin: 0;
background: linear-gradient(to bottom, #3498db, #2c3e50);
font-family: 'Jua', sans-serif;
color: #ecf0f1;
overflow: hidden;
transition: background 1s ease-in-out;
}
.game-container {
position: relative;
width: 90vmin;
height: 80vmin;
max-width: 450px;
max-height: 700px;
background-color: #34495e;
border-radius: 20px;
box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
overflow: hidden;
display: flex;
flex-direction: column;
align-items: center;
animation: fadeIn 1s ease-in-out;
}
@keyframes fadeIn {
from { opacity: 0; transform: translateY(20px); }
to { opacity: 1; transform: translateY(0); }

}
.game-header {
position: absolute;
top: 15px;
left: 50%;
transform: translateX(-50%);
z-index: 10;
font-size: 28px;
font-weight: bold;
color: #ecf0f1;
padding: 8px 20px;
border-radius: 15px;
background-color: rgba(0, 0, 0, 0.6);
backdrop-filter: blur(5px);
animation: pulse 2s infinite;
}
@keyframes pulse {
0% { transform: translateX(-50%) scale(1); }
50% { transform: translateX(-50%) scale(1.05); }
100% { transform: translateX(-50%) scale(1); }
}
.super-jump-status {
position: absolute;
top: 75px;
left: 50%;
transform: translateX(-50%);
z-index: 10;
font-size: 16px;
font-weight: bold;
color: #ecf0f1;
padding: 5px 10px;
border-radius: 8px;
background-color: rgba(0, 0, 0, 0.5);
transition: opacity 0.3s;
}
.super-jump-ready {
background-color: #3498db;
}
.game-over-screen {

display: none;
position: absolute;
top: 0;
left: 0;
width: 100%;
height: 100%;
background-color: rgba(0, 0, 0, 0.9);
color: white;
flex-direction: column;
justify-content: center;
align-items: center;
text-align: center;
z-index: 100;
font-size: 32px;
animation: slideIn 0.5s ease-out;
}
.stage-transition-screen {
display: none;
position: absolute;
top: 0;
left: 0;
width: 100%;
height: 100%;
background-color: rgba(0, 0, 0, 0.9);
color: white;
flex-direction: column;
justify-content: center;
align-items: center;
text-align: center;
z-index: 100;
font-size: 26px;
padding: 20px;
box-sizing: border-box;
animation: fadeIn 0.5s ease-in-out;
}
@keyframes slideIn {
from { transform: translateY(-100%); }
to { transform: translateY(0); }
}
.restart-button, .next-stage-button {

padding: 12px 24px;
font-size: 22px;
cursor: pointer;
border-radius: 15px;
border: none;
margin-top: 25px;
background: linear-gradient(to right, #e74c3c, #c0392b);
color: white;
box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
transition: transform 0.2s, box-shadow 0.2s;
}
.restart-button:hover, .next-stage-button:hover {
transform: translateY(-3px);
box-shadow: 0 8px 16px rgba(0, 0, 0, 0.4);
}
canvas {
display: block;
width: 100%;
height: 100%;
}
</style>
</head>
<body>
<div class="game-container">
<div class="game-header">
점수: <span id="score">0</span>
</div>
<div class="super-jump-status" id="superJumpStatus">슈퍼 점프
(20점 달성 시 해제)</div>
<canvas id="gameCanvas"></canvas>
<div class="game-over-screen" id="gameOverScreen">
게임 오버<br>
<span id="finalScore"></span>
<button class="restart-button" id="restartButton">다시
시작</button>
</div>
<div class="stage-transition-screen" id="stageTransitionScreen">
<span id="stageTransitionMessage"></span>
<button class="next-stage-button" id="nextStageButton">다음
단계로</button>
</div>

</div>
<script>
// DOM 요소 가져오기
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const scoreDisplay = document.getElementById('score');
const gameOverScreen =
document.getElementById('gameOverScreen');
const finalScoreDisplay = document.getElementById('finalScore');
const restartButton = document.getElementById('restartButton');
const superJumpStatus =
document.getElementById('superJumpStatus');
const stageTransitionScreen =
document.getElementById('stageTransitionScreen');
const stageTransitionMessage =
document.getElementById('stageTransitionMessage');
const nextStageButton =
document.getElementById('nextStageButton');
let isGameOver = false;
let isTransitioning = false;
let score = 0;
let platforms = [];
let player = {
x: 0,
y: 0,
width: 30,
height: 30,
color: '#3498db',
velocityX: 0,
velocityY: 0,
gravity: 0.5,
jumpStrength: -10, // 점프 속도
};
const basePlatformGap = 100;
const basePlatformSpeed = 5;
let difficultyMultiplier = 1;
let stage = 1;
// 슈퍼 점프 관련 변수
const superJumpStrength = -18; // 슈퍼 점프 속도

const superJumpCooldown = 5000; // 5초
let isSuperJumpReady = false;
let superJumpTimer = 0;
let superJumpUnlocked = false; // 슈퍼 점프 잠금 해제 여부
// 게임 상태를 초기화하는 함수
function resetGameState() {
isGameOver = false;
isTransitioning = false;
score = 0;
platforms = [];
player.x = canvas.width / 2 - player.width / 2;
player.y = canvas.height - 50 - player.height;
player.velocityX = 0;
player.velocityY = 0;
difficultyMultiplier = 1; // 난이도 배수를 초기값으로 리셋
isSuperJumpReady = false;
superJumpUnlocked = false;
superJumpTimer = 0;
updateSuperJumpStatus();
scoreDisplay.textContent = score;
}
// 플랫폼을 생성하고 platforms 배열에 추가하는 함수
function createPlatform(y) {
// 점수에 따라 플랫폼 폭을 줄여 난이도 상승
const minWidth = 50;
const maxWidth = 150 - score / 50;
const platformWidth = Math.max(minWidth, Math.random() *
(maxWidth - minWidth) + minWidth);
// 플레이어 위치를 기준으로 플랫폼 X 좌표를 조정하여 게임성을 높임
const minX = Math.max(0, player.x - 120);
const maxX = Math.min(canvas.width - platformWidth, player.x
+ 120);
const platformX = Math.random() * (maxX - minX) + minX;
const platform = {
x: platformX,
y: y,
width: platformWidth,
height: 20,
color: '#2ecc71',

type: 'normal',
isScored: false,
};
// 10% 확률로 죽는 발판 생성 (점수가 20점 이상일 때만)
if (score >= 20 && Math.random() < 0.1) {
platform.color = '#e74c3c';
platform.type = 'dying';
// 죽는 발판 근처에 안전한 발판 추가
const safePlatformWidth = 80;
let safePlatformX;
if (platform.x < canvas.width / 2) {
// 죽는 발판이 왼쪽에 있으면, 오른쪽에 안전한 발판 생성
safePlatformX = platform.x + platform.width +
Math.random() * 50 + 20;
} else {
// 죽는 발판이 오른쪽에 있으면, 왼쪽에 안전한 발판 생성
safePlatformX = platform.x - safePlatformWidth -
Math.random() * 50 - 20;
}
// 화면 경계 체크
if (safePlatformX < 0) safePlatformX = 0;
if (safePlatformX + safePlatformWidth > canvas.width)
safePlatformX = canvas.width - safePlatformWidth;
const safePlatform = {
x: safePlatformX,
y: y,
width: safePlatformWidth,
height: 20,
color: '#1abc9c', // 안전 발판은 눈에 띄게 다른 색상
type: 'normal',
isScored: false,
};
platforms.push(safePlatform);
}
platforms.push(platform);
}
// 게임 상태를 업데이트하는 함수

function update() {
if (isGameOver || isTransitioning) {
return;
}
// 공의 수평 이동 속도를 키보드 입력에 따라 설정
player.x += player.velocityX * difficultyMultiplier;
// 공에 중력 적용
player.velocityY += player.gravity;
player.y += player.velocityY;
// 공이 화면 밖으로 나가지 않도록 경계 설정
if (player.x < 0) {
player.x = 0;
}
if (player.x + player.width > canvas.width) {
player.x = canvas.width - player.width;
}
// 공과 플랫폼 간의 충돌 감지
for (let i = 0; i < platforms.length; i++) {
const p = platforms[i];
if (
player.y + player.height > p.y &&
player.y + player.height < p.y + p.height &&
player.x + player.width > p.x &&
player.x < p.x + p.width &&
player.velocityY > 0
) {
if (p.type === 'dying') {
endGame();
return;

}
if (!p.isScored) {
score++;

scoreDisplay.textContent = score;

p.isScored = true;
// 20점 달성 시 슈퍼 점프 잠금 해제
if (score >= 20 && !superJumpUnlocked) {
superJumpUnlocked = true;
isSuperJumpReady = true;

updateSuperJumpStatus();
}
}
player.y = p.y - player.height;
player.velocityY = player.jumpStrength;
}
}
// 공이 화면 중앙 위로 올라가면 화면 스크롤
if (player.y < canvas.height * 0.4) {
const scrollAmount = canvas.height * 0.4 - player.y;
player.y = canvas.height * 0.4;
platforms.forEach(p => p.y += scrollAmount);
difficultyMultiplier = 1 + score * 0.005; // 점수에 따라
난이도 상승
}
// 스테이지 전환 조건 확인
if (stage === 1 && score >= 50) {
showTransitionMessage("물을 얻었어! 이제 오봉댐에다 물을
넣으러 가자!");
return;
} else if (stage === 2 && score >= 100) {
showTransitionMessage("물을 오봉댐에다 넣었어! 이제 더 높은
곳으로 가보자!");
return;
} else if (stage === 3 && score >= 200) {
showTransitionMessage("세번째 목표 달성! 마지막까지
힘내자!");
return;
}
// 새로운 플랫폼 생성 (점수에 따라 발판 간격이 넓어짐)
const dynamicPlatformGap = basePlatformGap + score * 0.5;
if (platforms.length > 0) {
while (platforms[platforms.length - 1].y >
-dynamicPlatformGap) {
createPlatform(platforms[platforms.length - 1].y -
dynamicPlatformGap);
}
}
// 화면 아래로 사라진 플랫폼 제거

platforms = platforms.filter(p => p.y < canvas.height);
// 공이 화면 아래로 떨어지면 게임 오버
if (player.y > canvas.height) {
endGame();
}
}
// 화면에 요소를 그리는 함수
function draw() {
// 배경 그라데이션 추가
ctx.clearRect(0, 0, canvas.width, canvas.height);
let gradient;
if (stage === 1) {
gradient = ctx.createLinearGradient(0, 0, 0,
canvas.height);
gradient.addColorStop(0, '#34495e');
gradient.addColorStop(1, '#2c3e50');
} else if (stage === 2) {
gradient = ctx.createLinearGradient(0, 0, 0,
canvas.height);
gradient.addColorStop(0, '#5D8B4E');
gradient.addColorStop(1, '#2C5E4E');
} else { // Stage 3 이상
gradient = ctx.createLinearGradient(0, 0, 0,
canvas.height);
gradient.addColorStop(0, '#FFC300'); // 새로운 배경 색상
gradient.addColorStop(1, '#FF5733');
}
ctx.fillStyle = gradient;
ctx.fillRect(0, 0, canvas.width, canvas.height);
// 플랫폼 그리기
for (const p of platforms) {
ctx.fillStyle = p.color;
ctx.beginPath();
ctx.roundRect(p.x, p.y, p.width, p.height, [8]); // 둥근
모서리 추가
ctx.fill();
}
// 공 그리기

ctx.fillStyle = player.color;
ctx.beginPath();
ctx.arc(player.x + player.width / 2, player.y +
player.height / 2, player.width / 2, 0, Math.PI * 2); // 네모가 아닌
원으로 변경
ctx.fill();
}
// 게임의 메인 루프
function gameLoop() {
if (isGameOver || isTransitioning) {
return;
}
update();
draw();
requestAnimationFrame(gameLoop);
}
// 게임 시작 함수
function startGame(newStage = 1) {
stage = newStage;
// 게임 상태를 완전히 초기화
resetGameState();
// 초기 플랫폼 생성
const startingPlatform = {
x: canvas.width / 2 - 100,
y: canvas.height - 50,
width: 200,
height: 20,
color: '#1abc9c',
type: 'normal',
isScored: false,
};
platforms.push(startingPlatform);
gameOverScreen.style.display = 'none';
stageTransitionScreen.style.display = 'none';
restartButton.removeEventListener('click', startGame);
gameLoop();
}

// 게임 종료 함수
function endGame() {
isGameOver = true;
finalScoreDisplay.textContent = `최종 점수: ${score} 점`;
gameOverScreen.style.display = 'flex';
restartButton.addEventListener('click', () => startGame(1));
// 게임 종료 후 스테이지 1로 다시 시작
}
// 스테이지 전환 메시지 표시
function showTransitionMessage(message) {
isTransitioning = true;
stageTransitionMessage.textContent = message;
stageTransitionScreen.style.display = 'flex';
nextStageButton.addEventListener('click', () =>
startGame(stage + 1));
}
// 슈퍼 점프 상태 업데이트 함수
function updateSuperJumpStatus() {
if (superJumpUnlocked) {
if (score <= 25) {
if (isSuperJumpReady) {
superJumpStatus.textContent = '슈퍼 점프 준비 완료!
(R)';
superJumpStatus.classList.add('super-jump-ready');
} else {
let timeLeft = Math.ceil(superJumpCooldown /
1000) - Math.floor(superJumpTimer / 1000);
superJumpStatus.textContent = `슈퍼 점프 대기
중... ${timeLeft}초`;
superJumpStatus.classList.remove('super-jump-ready');
}
} else {
superJumpStatus.textContent = `슈퍼 점프 (25점 초과로
사용 불가)`;
superJumpStatus.classList.remove('super-jump-ready');
isSuperJumpReady = false; // 25점 초과시 사용 불가
상태로
}

} else {
superJumpStatus.textContent = `슈퍼 점프 (20점에서 25점까지
사용 가능)`;
superJumpStatus.classList.remove('super-jump-ready');
}
}
// 슈퍼 점프 쿨다운 타이머
function startSuperJumpCooldown() {
isSuperJumpReady = false;
superJumpTimer = 0;
const timerInterval = setInterval(() => {
superJumpTimer += 1000;
updateSuperJumpStatus();
if (superJumpTimer >= superJumpCooldown) {
clearInterval(timerInterval);
isSuperJumpReady = true;
updateSuperJumpStatus();
}
}, 1000);
}
// 키보드 이벤트 리스너
window.addEventListener('keydown', (e) => {
if (isGameOver || isTransitioning) return;
const key = e.key.toLowerCase();
if (key === 'a') {
player.velocityX = -basePlatformSpeed;
} else if (key === 'd') {
player.velocityX = basePlatformSpeed;
} else if (key === 'r' && isSuperJumpReady && score <= 25) {
player.velocityY = superJumpStrength;
startSuperJumpCooldown();
}
});
window.addEventListener('keyup', (e) => {
const key = e.key.toLowerCase();
if (key === 'a' || key === 'd') {
player.velocityX = 0;
}
});

// 윈도우 크기 변경 시 캔버스 크기 조절
window.addEventListener('resize', () => {
const container = document.querySelector('.game-container');
canvas.width = container.clientWidth;
canvas.height = container.clientHeight;
// 리사이즈 후 게임 재시작
if (!isGameOver) {
startGame(stage);
}
});
// 윈도우 로드 시 게임 초기화
window.addEventListener('load', () => {
const container = document.querySelector('.game-container');
canvas.width = container.clientWidth;
canvas.height = container.clientHeight;
startGame();
});
</script>
</body>
</html>
