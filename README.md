# The-carebears
Carebears
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#eaf4ef">
<title>Meals & Water</title>

<style>
* { box-sizing: border-box; }

body {
margin: 0;
font-family: Arial, sans-serif;
background: #f2f7f4;
color: #20352c;
font-size: 18px;
line-height: 1.5;
}

header {
background: #dceee3;
text-align: center;
padding: 25px 15px;
}

header h1 {
margin: 0;
font-size: 32px;
color: #245c43;
}

header p { margin: 8px 0 0; }

main {
max-width: 760px;
margin: auto;
padding: 15px;
}

section {
background: white;
padding: 20px;
margin: 15px 0;
border-radius: 16px;
box-shadow: 0 2px 8px #0000000b;
}

h2 {
font-size: 23px;
color: #286044;
margin-top: 0;
}

h3 { font-size: 19px; }

label {
display: block;
font-weight: bold;
margin: 12px 0 5px;
}

input, select {
width: 100%;
min-height: 48px;
padding: 10px;
border: 1px solid #b9c9bf;
border-radius: 9px;
font-size: 17px;
background: white;
color: #20352c;
}

button {
min-height: 48px;
border: 0;
border-radius: 10px;
padding: 11px 16px;
margin: 7px 4px 4px 0;
background: #347653;
color: white;
font-size: 17px;
font-weight: bold;
cursor: pointer;
}

button.secondary {
background: #e4eee8;
color: #24543a;
}

button.danger { background: #a94444; }

button:focus, input:focus, select:focus {
outline: 3px solid #e5b95c;
outline-offset: 2px;
}

.small {
font-size: 15px;
color: #52645a;
}

.row {
display: flex;
gap: 10px;
flex-wrap: wrap;
}

.row > * { flex: 1; min-width: 120px; }

.stat {
background: #edf6ef;
padding: 14px;
border-radius: 12px;
text-align: center;
flex: 1;
min-width: 130px;
}

.stat strong {
display: block;
font-size: 25px;
color: #286044;
}

.progress {
height: 15px;
background: #e3e9e5;
border-radius: 20px;
overflow: hidden;
margin: 10px 0;
}

.progress div {
height: 100%;
width: 0%;
background: #4e9a6c;
transition: width .2s;
}

.entry {
border-bottom: 1px solid #e5ebe7;
padding: 12px 0;
}

.entry:last-child { border-bottom: 0; }

.entry button {
min-height: 38px;
padding: 7px 11px;
font-size: 14px;
}

.reminder {
background: #fff4d8;
color: #624914;
padding: 13px;
border-radius: 10px;
margin-top: 12px;
display: none;
}

footer {
text-align: center;
padding: 20px;
font-size: 14px;
color: #627168;
}

@media (max-width: 480px) {
header h1 { font-size: 28px; }
main { padding: 10px; }
section { padding: 16px; }
button { width: 100%; margin: 5px 0; }
.row button { width: 100%; }
}
</style>
</head>

<body>

<header>
<h1>🥗 Meals & Water</h1>
<p>Simple daily nutrition and hydration tracker</p>
</header>

<main>

<section>
<h2>👋 Welcome</h2>
<label for="personName">Your name (optional)</label>
<input id="personName" placeholder="Enter your name">
<p id="welcome" class="small">Let's take care of your health today!</p>

<label for="dayDate">Choose a date</label>
<input type="date" id="dayDate">
</section>

<section>
<h2>📊 Today's Progress</h2>
<div class="row">
<div class="stat">
<span>Calories</span>
<strong id="calories">0</strong>
<span class="small">kcal consumed</span>
</div>
<div class="stat">
<span>Protein</span>
<strong id="protein">0 g</strong>
<span class="small">estimated</span>
</div>
<div class="stat">
<span>Water</span>
<strong id="waterTotal">0 mL</strong>
<span class="small">drinks recorded</span>
</div>
</div>

<h3>Daily calorie goal</h3>
<label for="calorieGoal">Calorie goal (kcal)</label>
<input type="number" id="calorieGoal" min="0" value="2000">
<div class="progress"><div id="calorieBar"></div></div>
<p id="calorieStatus" class="small">0 of 2000 kcal</p>

<h3>Daily hydration goal</h3>
<label for="waterGoal">Water goal (mL)</label>
<input type="number" id="waterGoal" min="0" value="2000">
<div class="progress"><div id="waterBar"></div></div>
<p id="waterStatus" class="small">0 of 2000 mL</p>
</section>

<section>
<h2>🍽️ Add a Meal</h2>

<label for="mealType">Meal</label>
<select id="mealType">
<option>Breakfast</option>
<option>Lunch</option>
<option>Dinner</option>
<option>Snack</option>
</select>

<label for="foodChoice">Choose a food</label>
<select id="foodChoice">
<option value="Oatmeal|150|5">Oatmeal (150 kcal, 5 g protein)</option>
<option value="Boiled egg|78|6">Boiled egg (78 kcal, 6 g protein)</option>
<option value="Toast|80|3">Toast (80 kcal, 3 g protein)</option>
<option value="Banana|105|1">Banana (105 kcal, 1 g protein)</option>
<option value="Apple|95|0">Apple (95 kcal, 0 g protein)</option>
<option value="Yogurt|120|8">Yogurt (120 kcal, 8 g protein)</option>
<option value="Chicken breast|165|31">Chicken breast (165 kcal, 31 g protein)</option>
<option value="Rice|205|4">Cooked rice (205 kcal, 4 g protein)</option>
<option value="Salad|80|2">Salad (80 kcal, 2 g protein)</option>
<option value="Milk|122|8">Milk (122 kcal, 8 g protein)</option>
<option value="Lentils|230|18">Cooked lentils (230 kcal, 18 g protein)</option>
<option value="Almonds|164|6">Almonds (164 kcal, 6 g protein)</option>
<option value="Custom|0|0">Other / custom food</option>
</select>

<div id="customFoodFields" style="display:none">
<label for="customName">Food name</label>
<input id="customName" placeholder="Enter food name">
<label for="customCalories">Calories (kcal)</label>
<input id="customCalories" type="number" min="0" placeholder="e.g. 150">
<label for="customProtein">Protein (g)</label>
<input id="customProtein" type="number" min="0" step="0.1" placeholder="e.g. 8">
</div>

<label for="quantity">Number of servings</label>
<input id="quantity" type="number" min="0.1" step="0.1" value="1">

<button id="addMeal">+ Add meal</button>
<p class="small">Nutrition values are approximate. Actual amounts depend on serving size and preparation.</p>
</section>

<section>
<h2>🥤 Track Your Drinks</h2>

<label for="drinkType">Drink type</label>
<select id="drinkType">
<option>Water</option>
<option>Milk</option>
<option>Tea</option>
<option>Coffee</option>
<option>Juice</option>
<option>Other</option>
</select>

<label for="drinkAmount">Amount (mL)</label>
<input id="drinkAmount" type="number" min="1" value="250">

<button id="addDrink">+ Add drink</button>

<p class="small">Hydration needs vary. Follow your healthcare professional's advice if you have a fluid restriction.</p>
</section>

<section>
<h2>📝 Today's Food and Drinks</h2>
<div id="entries">
<p class="small">Nothing recorded yet.</p>
</div>
</section>

<section>
<h2>⏰ Reminders</h2>
<p>Set reminders to help you remember meals and drinks.</p>

<label for="reminderType">Reminder type</label>
<select id="reminderType">
<option>Drink water</option>
<option>Breakfast</option>
<option>Lunch</option>
<option>Dinner</option>
<option>Snack</option>
</select>

<label for="reminderTime">Reminder time</label>
<input type="time" id="reminderTime" value="10:00">

<button id="addReminder">+ Add reminder</button>
<button class="secondary" id="testSound">Test sound</button>

<div id="reminderList"></div>
<div id="reminderMessage" class="reminder" role="status"></div>

<p class="small">
Keep this website open for reminders. iPhone Safari may pause reminders when the screen is locked or the browser is closed. This version does not provide guaranteed background or lock-screen notifications.
</p>
</section>

<section>
<h2>💾 Backup & Restore</h2>
<p>Save a backup of your personal records so you can restore them later.</p>

<button id="exportBackup">⬇ Download my backup</button>

<label for="backupFile">Restore from a backup file</label>
<input type="file" id="backupFile" accept=".json,application/json">
<button class="secondary" id="importBackup">Restore backup</button>

<p class="small">
Your tracking information is saved in this browser on this device. Download backups regularly. Clearing browser data may erase your records.
</p>
</section>

<section>
<h2>🔒 Your Privacy</h2>
<p>
This is a public website, but your personal tracking information is saved locally in your own browser. Other visitors cannot see your records through the website.
</p>
<p class="small">
Records do not automatically transfer between devices or browsers. Anyone using the same browser profile on your device may be able to access locally saved information.
</p>
<button class="danger" id="clearDay">Clear this day's records</button>
</section>

</main>

<footer>
Meals & Water • Simple healthy habits, one day at a time 💚
</footer>

<script>
"use strict";

const STORAGE_KEY = "meals-water-app-v2";

const today = () => {
const d = new Date();
return d.getFullYear() + "-" +
String(d.getMonth()+1).padStart(2,"0") + "-" +
String(d.getDate()).padStart(2,"0");
};

let state = {
name: "",
calorieGoal: 2000,
waterGoal: 2000,
days: {},
reminders: []
};

let lastReminderMinute = "";

function loadState() {
try {
const saved = localStorage.getItem(STORAGE_KEY);
if (saved) {
const parsed = JSON.parse(saved);
if (parsed && typeof parsed === "object") {
state = {
name: typeof parsed.name === "string" ? parsed.name : "",
calorieGoal: Number(parsed.calorieGoal) || 2000,
waterGoal: Number(parsed.waterGoal) || 2000,
days: parsed.days && typeof parsed.days === "object" ? parsed.days : {},
reminders: Array.isArray(parsed.reminders) ? parsed.reminders : []
};
}
}
} catch (error) {
alert("Saved information could not be read. Your existing browser data may need to be restored from backup.");
}
}

function saveState() {
try {
localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
} catch (error) {
alert("Your browser could not save the information. Please download a backup and check available storage.");
}
}

function selectedDate() {
return document.getElementById("dayDate").value || today();
}

function dayData(date = selectedDate()) {
if (!state.days[date]) {
state.days[date] = { entries: [] };
}
if (!Array.isArray(state.days[date].entries)) {
state.days[date].entries = [];
}
return state.days[date];
}

function safeText(value) {
return String(value).replace(/[&<>"']/g, char => ({
"&": "&amp;",
"<": "&lt;",
">": "&gt;",
'"': "&quot;",
"'": "&#039;"
})[char]);
}

function render() {
const date = selectedDate();
const entries = dayData(date).entries;

let calories = 0;
let protein = 0;
let water = 0;

entries.forEach(entry => {
if (entry.kind === "meal") {
calories += Number(entry.calories) || 0;
protein += Number(entry.protein) || 0;
}
if (entry.kind === "drink") {
water += Number(entry.amount) || 0;
}
});

document.getElementById("calories").textContent = Math.round(calories);
document.getElementById("protein").textContent = protein.toFixed(1).replace(/\.0$/, "") + " g";
document.getElementById("waterTotal").textContent = Math.round(water) + " mL";

const calorieGoal = Number(state.calorieGoal) || 0;
const waterGoal = Number(state.waterGoal) || 0;

document.getElementById("calorieGoal").value = calorieGoal;
document.getElementById("waterGoal").value = waterGoal;

document.getElementById("calorieBar").style.width =
Math.min(100, calorieGoal ? calories / calorieGoal * 100 : 0) + "%";
document.getElementById("waterBar").style.width =
Math.min(100, waterGoal ? water / waterGoal * 100 : 0) + "%";

document.getElementById("calorieStatus").textContent =
Math.round(calories) + " of " + calorieGoal + " kcal";
document.getElementById("waterStatus").textContent =
Math.round(water) + " of " + waterGoal + " mL";

document.getElementById("personName").value = state.name;
document.getElementById("welcome").textContent =
state.name ? "Welcome, " + state.name + "! Let's take care of your health today." :
"Let's take care of your health today!";

const container = document.getElementById("entries");
container.innerHTML = "";

if (!entries.length) {
container.innerHTML = '<p class="small">Nothing recorded yet.</p>';
}

entries.forEach((entry, index) => {
const div = document.createElement("div");
div.className = "entry";

const description = entry.kind === "meal"
? "🍽️ " + safeText(entry.mealType) + ": " + safeText(entry.name) +
" — " + entry.calories + " kcal, " + entry.protein + " g protein"
: "🥤 " + safeText(entry.name) + " — " + entry.amount + " mL";

div.innerHTML =
'<div>' + description + '</div>' +
'<button class="secondary" data-remove="' + index + '">Remove</button>';

container.appendChild(div);
});

container.querySelectorAll("[data-remove]").forEach(button => {
button.addEventListener("click", () => {
const index = Number(button.dataset.remove);
dayData().entries.splice(index, 1);
saveState();
render();
});
});

renderReminders();
}

function addEntry(entry) {
dayData().entries.push({
...entry,
createdAt: new Date().toISOString()
});
saveState();
render();
}

document.getElementById("dayDate").value = today();

document.getElementById("personName").addEventListener("input", event => {
state.name = event.target.value;
saveState();
document.getElementById("welcome").textContent =
state.name ? "Welcome, " + state.name + "! Let's take care of your health today." :
"Let's take care of your health today!";
});

document.getElementById("dayDate").addEventListener("change", render);

document.getElementById("calorieGoal").addEventListener("change", event => {
state.calorieGoal = Math.max(0, Number(event.target.value) || 0);
saveState();
render();
});

document.getElementById("waterGoal").addEventListener("change", event => {
state.waterGoal = Math.max(0, Number(event.target.value) || 0);
saveState();
render();
});

document.getElementById("foodChoice").addEventListener("change", event => {
document.getElementById("customFoodFields").style.display =
event.target.value.startsWith("Custom|") ? "block" : "none";
});

document.getElementById("addMeal").addEventListener("click", () => {
const quantity = Number(document.getElementById("quantity").value);

if (!Number.isFinite(quantity) || quantity <= 0) {
alert("Please enter a valid serving amount.");
return;
}

const selected = document.getElementById("foodChoice").value.split("|");
let [name, calories, protein] = selected;

if (name === "Custom") {
name = document.getElementById("customName").value.trim();
calories = Number(document.getElementById("customCalories").value);
protein = Number(document.getElementById("customProtein").value);

if (!name || !Number.isFinite(calories) || calories < 0 ||
!Number.isFinite(protein) || protein < 0) {
alert("Please enter a food name and valid calorie and protein values.");
return;
}
}

addEntry({
kind: "meal",
mealType: document.getElementById("mealType").value,
name,
calories: Math.round(Number(calories) * quantity),
protein: Math.round(Number(protein) * quantity * 10) / 10
});

document.getElementById("quantity").value = 1;
document.getElementById("customName").value = "";
document.getElementById("customCalories").value = "";
document.getElementById("customProtein").value = "";
});

document.getElementById("addDrink").addEventListener("click", () => {
const amount = Number(document.getElementById("drinkAmount").value);

if (!Number.isFinite(amount) || amount <= 0) {
alert("Please enter a valid drink amount.");
return;
}

addEntry({
kind: "drink",
name: document.getElementById("drinkType").value,
amount: Math.round(amount)
});
});

function renderReminders() {
const list = document.getElementById("reminderList");
list.innerHTML = "";

if (!state.reminders.length) {
list.innerHTML = '<p class="small">No reminders added yet.</p>';
return;
}

state.reminders.forEach((reminder, index) => {
const div = document.createElement("div");
div.className = "entry";
div.textContent = reminder.type + " at " + reminder.time + " ";

const button = document.createElement("button");
button.className = "secondary";
button.textContent = "Remove";
button.addEventListener("click", () => {
state.reminders.splice(index, 1);
saveState();
renderReminders();
});

div.appendChild(button);
list.appendChild(div);
});
}

document.getElementById("addReminder").addEventListener("click", () => {
const type = document.getElementById("reminderType").value;
const time = document.getElementById("reminderTime").value;

if (!time) {
alert("Please choose a reminder time.");
return;
}

if (state.reminders.some(r => r.time === time && r.type === type)) {
alert("This reminder already exists.");
return;
}

state.reminders.push({ type, time });
saveState();
renderReminders();
});

function playSound() {
try {
const AudioContext = window.AudioContext || window.webkitAudioContext;
if (!AudioContext) return;

const context = new AudioContext();
const oscillator = context.createOscillator();
const gain = context.createGain();

oscillator.connect(gain);
gain.connect(context.destination);
oscillator.frequency.value = 700;
gain.gain.value = 0.15;

oscillator.start();
oscillator.stop(context.currentTime + 0.35);
oscillator.onended = () => context.close();
} catch (error) {
console.log("Sound is unavailable in this browser.");
}
}

document.getElementById("testSound").addEventListener("click", playSound);

function checkReminders() {
const now = new Date();
const time = String(now.getHours()).padStart(2, "0") + ":" +
String(now.getMinutes()).padStart(2, "0");

const minuteKey = today() + " " + time;

if (minuteKey === lastReminderMinute) return;

const due = state.reminders.filter(r => r.time === time);
if (!due.length) return;

lastReminderMinute = minuteKey;

const message = due.map(r => r.type).join(", ");
const banner = document.getElementById("reminderMessage");
banner.textContent = "⏰ Reminder: " + message;
banner.style.display = "block";

playSound();
}

document.getElementById("exportBackup").addEventListener("click", () => {
saveState();

const backup = {
app: "Meals & Water",
version: 2,
exportedAt: new Date().toISOString(),
data: state
};

const blob = new Blob([JSON.stringify(backup, null, 2)], {
type: "application/json"
});

const url = URL.createObjectURL(blob);
const link = document.createElement("a");
link.href = url;
link.download = "meals-water-backup-" + today() + ".json";
document.body.appendChild(link);
link.click();
link.remove();
URL.revokeObjectURL(url);
});

document.getElementById("importBackup").addEventListener("click", async () => {
const file = document.getElementById("backupFile").files[0];

if (!file) {
alert("Please choose your backup file first.");
return;
}

try {
const text = await file.text();
const backup = JSON.parse(text);
const imported = backup.data || backup;

if (!imported || typeof imported !== "object" ||
!imported.days || typeof imported.days !== "object" ||
!Array.isArray(imported.reminders)) {
throw new Error("Invalid backup format");
}

const confirmed = confirm(
"Restoring this backup will replace the records currently saved in this browser. Continue?"
);

if (!confirmed) return;

state = {
name: typeof imported.name === "string" ? imported.name : "",
calorieGoal: Number(imported.calorieGoal) || 2000,
waterGoal: Number(imported.waterGoal) || 2000,
days: imported.days,
reminders: imported.reminders
};

saveState();
render();
alert("Your backup has been restored successfully.");
} catch (error) {
alert("This backup file could not be restored. Please select a valid Meals & Water backup.");
}
});

document.getElementById("clearDay").addEventListener("click", () => {
if (!confirm("Are you sure you want to delete all records for this date?")) {
return;
}

delete state.days[selectedDate()];
saveState();
render();
});

loadState();
render();

setInterval(checkReminders, 15000);

document.addEventListener("visibilitychange", () => {
if (!document.hidden) {
checkReminders();
render();
}
});
</script>

</body>
</html>
