<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Silvera-c</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
  color: white;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 100vh;
}

.app {
  margin-top: 50px;
  width: 90%;
  max-width: 450px;
  text-align: center;
}

h1 {
  font-size: 42px;
  margin-bottom: 5px;
  background: linear-gradient(90deg, #ff3cac, #784ba0, #2b86c5);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: rainbowText 5s linear infinite;
}

@keyframes rainbowText {
  0% {background-position: 0%;}
  100% {background-position: 200%;}
}

.subtitle {
  font-size: 14px;
  opacity: 0.7;
  margin-bottom: 15px;
}

.copyright {
  font-size: 12px;
  opacity: 0.5;
  margin-bottom: 10px;
}

.input-box {
  display: flex;
  margin-top: 15px;
}

input {
  flex: 1;
  padding: 12px;
  border: none;
  border-radius: 5px 0 0 5px;
  background: linear-gradient(90deg, #ff6ec4, #7873f5, #1fd1f9);
  color: #111;
  font-weight: bold;
}

button {
  padding: 12px 18px;
  border: none;
  background: linear-gradient(90deg, #f6d365, #fda085, #ff7e5f);
  color: #111;
  border-radius: 0 5px 5px 0;
  cursor: pointer;
  font-weight: bold;
  transition: transform 0.2s ease, opacity 0.2s ease;
}

button:hover {
  transform: scale(1.05);
  opacity: 0.9;
}

.controls {
  display: flex;
  justify-content: space-between;
  margin-top: 15px;
  font-size: 13px;
}

.clear-btn {
  background: linear-gradient(90deg, #ff512f, #dd2476, #ff416c);
  border-radius: 5px;
  padding: 6px 10px;
}

ul {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

li {
  padding: 12px;
  margin: 8px 0;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: linear-gradient(90deg, #11998e, #38ef7d, #ffb347);
  color: #111;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s ease;
}

li:hover { transform: scale(1.02); }

.task-text.completed {
  text-decoration: line-through;
  opacity: 0.6;
}

.delete-btn {
  background: linear-gradient(90deg, #fc00ff, #00dbde);
  border-radius: 5px;
  padding: 5px 10px;
  color: #111;
  font-weight: bold;
}

.ai-section {
  margin-top: 25px;
  background: linear-gradient(135deg, #ff9a9e, #fad0c4, #fbc2eb);
  padding: 15px;
  border-radius: 10px;
  color: #111;
}

.ai-title {
  font-size: 14px;
  margin-bottom: 8px;
  font-weight: bold;
}

#aiOutput {
  margin-top: 10px;
  min-height: 40px;
  font-weight: bold;
}
</style>
</head>

<body>

<div class="app">
  <h1>Silvera-c</h1>
  <div class="copyright">© 2026 ÀÑDRØÌD 18</div>
  <p class="subtitle">Organize. Execute. Win.</p>

  <div class="input-box">
    <input type="text" id="taskInput" placeholder="Type your task...">
    <button onclick="addTask()">+</button>
  </div>

  <div class="controls">
    <span id="taskCounter">0 Tasks</span>
    <button class="clear-btn" onclick="clearTasks()">Clear All</button>
  </div>

  <ul id="taskList"></ul>

  <!-- SILVER AI -->
  <div class="ai-section">
    <div class="ai-title">🤖 Silver AI Assistant</div>
    <div class="input-box">
      <input type="text" id="aiInput" placeholder="Ask Silver for advice...">
      <button onclick="askAI()">Ask</button>
    </div>
    <div id="aiOutput"></div>
  </div>
</div>

<script>
const taskInput = document.getElementById("taskInput");
const taskList = document.getElementById("taskList");
const taskCounter = document.getElementById("taskCounter");
const aiOutput = document.getElementById("aiOutput");

document.addEventListener("DOMContentLoaded", loadTasks);

taskInput.addEventListener("keypress", e => {
  if (e.key === "Enter") addTask();
});

function addTask() {
  const text = taskInput.value.trim();
  if (!text) return;
  createTask(text, false);
  saveToStorage();
  taskInput.value = "";
  updateCounter();
}

function createTask(text, completed) {
  const li = document.createElement("li");
  const span = document.createElement("span");
  span.textContent = text;
  span.classList.add("task-text");
  if (completed) span.classList.add("completed");

  span.onclick = () => {
    span.classList.toggle("completed");
    saveToStorage();
  };

  const del = document.createElement("button");
  del.textContent = "X";
  del.classList.add("delete-btn");
  del.onclick = () => {
    li.remove();
    saveToStorage();
    updateCounter();
  };

  li.appendChild(span);
  li.appendChild(del);
  taskList.appendChild(li);
}

function saveToStorage() {
  const tasks = [];
  document.querySelectorAll("#taskList li").forEach(li => {
    tasks.push({
      text: li.querySelector(".task-text").textContent,
      completed: li.querySelector(".task-text").classList.contains("completed")
    });
  });
  localStorage.setItem("silveraTasks", JSON.stringify(tasks));
}

function loadTasks() {
  const tasks = JSON.parse(localStorage.getItem("silveraTasks")) || [];
  tasks.forEach(t => createTask(t.text, t.completed));
  updateCounter();
}

function clearTasks() {
  localStorage.removeItem("silveraTasks");
  taskList.innerHTML = "";
  updateCounter();
}

function updateCounter() {
  taskCounter.textContent =
    document.querySelectorAll("#taskList li").length + " Tasks";
}

/* SILVER AI LOGIC */
function askAI() {
  const input = document.getElementById("aiInput").value.toLowerCase();
  let response = "";

  if (input.includes("focus")) {
    response = "Turn off distractions. Work 25 minutes. Rest 5. Repeat.";
  } else if (input.includes("motivate")) {
    response = "Discipline beats motivation. Start now, even small.";
  } else if (input.includes("tired")) {
    response = "Stand up. Drink water. Take a 3 minute reset.";
  } else if (input.includes("study")) {
    response = "Break your topic into small parts and test yourself.";
  } else {
    response = "Stay consistent. Small progress daily wins big.";
  }

  aiOutput.textContent = response;
  document.getElementById("aiInput").value = "";
}
</script>

</body>
</html>
