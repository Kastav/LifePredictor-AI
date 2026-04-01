<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LifeAI - Complete Demo</title>

<style>
body {
    font-family: 'Segoe UI', sans-serif;
    background: radial-gradient(circle at top, #0f172a, #020617);
    color: #e2e8f0;
    padding: 20px;
}

.container {
    max-width: 450px;
    margin: auto;
}

.card {
    background: rgba(255,255,255,0.05);
    border-radius: 20px;
    padding: 18px;
    margin-top: 15px;
}

input, select {
    width: 100%;
    padding: 12px;
    margin-top: 8px;
    border-radius: 12px;
    background: #020617;
    color: white;
    border: none;
}

button {
    width: 100%;
    padding: 14px;
    margin-top: 12px;
    border-radius: 12px;
    background: linear-gradient(135deg,#22c55e,#4ade80);
    font-weight: bold;
    border: none;
}

.small {
    font-size: 12px;
    opacity: 0.7;
}
</style>
</head>

<body>
<div class="container">

<h2>🚀 LifeAI - Complete Demo</h2>

<!-- LOGIN -->
<div class="card">
<h3>Login</h3>
<input type="email" id="email" placeholder="Email">
<button onclick="login()">Login</button>
</div>

<!-- INPUT -->
<div class="card">
<h3>Analyze Yourself</h3>
<input type="date" id="dob">
<input type="time" id="tob">
<input type="text" id="pob" placeholder="Place">
<select id="goal">
<option value="career">Career</option>
<option value="money">Money</option>
<option value="health">Health</option>
</select>
<button onclick="predict()">Analyze</button>
</div>

<!-- RESULT -->
<div id="output" class="card"></div>

<!-- FEEDBACK -->
<div class="card">
<button onclick="feedback(true)">✅ Correct</button>
<button onclick="feedback(false)">❌ Wrong</button>
</div>

<!-- SHARE -->
<div class="card">
<button onclick="share()">📤 Share</button>
</div>

<!-- PREMIUM -->
<div class="card">
<button onclick="buy()">Unlock Premium 🔓</button>
<p class="small">Demo only. Real AI backend possible later.</p>
</div>

<!-- DASHBOARD -->
<div id="stats" class="card"></div>

</div>

<script>
// -----------------------------
// SIMULATED BACKEND STORAGE
let backend = {
    users: [],
    feedbacks: []
};

// -----------------------------
// LOGIN FUNCTION
function login(){
    let email = document.getElementById("email").value;
    if(!email){ alert("Enter email"); return; }
    localStorage.setItem("user", email);
    alert("Logged in as " + email);
}

// -----------------------------
// SIMULATED AI PREDICTION
function predict(){
    let dob = document.getElementById("dob").value;
    let tob = document.getElementById("tob").value;
    let pob = document.getElementById("pob").value;
    let goal = document.getElementById("goal").value;

    if(!dob || !tob || !pob){ alert("Fill all fields"); return; }

    // Save user entry in backend
    backend.users.push({dob, tob, pob, goal, user: localStorage.getItem("user") || "Guest"});

    // AI simulation logic (simple)
    let messages = [
        "Your decision path looks positive 🔥",
        "Challenges ahead, but you can overcome 💪",
        "Focus on your skills and opportunities 🌱",
        "Good opportunities will come if you act wisely 🌟"
    ];
    let result = messages[Math.floor(Math.random()*messages.length)];

    document.getElementById("output").innerHTML = `<strong>Prediction:</strong><br>${result}`;

    updateStats();
}

// -----------------------------
// FEEDBACK FUNCTION
function feedback(correct){
    backend.feedbacks.push(correct);
    alert("Feedback saved. Total feedbacks: " + backend.feedbacks.length);
    updateStats();
}

// -----------------------------
// SHARE FUNCTION
function share(){
    if(navigator.share){
        navigator.share({
            title: "LifeAI Demo",
            text: "Try this AI decision intelligence demo",
            url: window.location.href
        });
    } else {
        alert("Sharing not supported in this browser");
    }
}

// -----------------------------
// PREMIUM FUNCTION (DEMO)
function buy(){
    alert("Premium feature activated (demo only). Real AI backend can unlock advanced insights.");
}

// -----------------------------
// DASHBOARD FUNCTION
function updateStats(){
    document.getElementById("stats").innerHTML = `
        <h3>📊 Dashboard</h3>
        Total Users Analyzed: ${backend.users.length} <br>
        Feedbacks Submitted: ${backend.feedbacks.length}
    `;
}

// Initialize dashboard
updateStats();

</script>
</body>
</html>
