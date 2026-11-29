

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Wallet Security Lab</title>
<style>
body {
  background:#0b1220;
  color:#e5e7eb;
  font-family:Arial,sans-serif;
  padding:20px;
}
main {
  max-width:480px;
  margin:25px auto;
}
.card {
  background:#172235;
  padding:20px;
  border-radius:14px;
  margin:16px 0;
}
h1 {color:#60a5fa}
button {
  width:100%;
  padding:14px;
  margin:8px 0;
  border:0;
  border-radius:8px;
  background:#2563eb;
  color:white;
  font-size:16px;
}
.log {
  background:#0b1220;
  padding:12px;
  border-radius:8px;
  margin-top:8px;
  font-size:13px;
}
small {color:#fbbf24}
</style>
</head>
<body>
<main>
<h1>Wallet Security Lab</h1>
<p>Interactive cybersecurity training</p>

<div class="card">
<h3>Demo Wallet</h3>
<p id="wallet">Status: Disconnected</p>
<button onclick="connect()">Connect Demo Wallet</button>
</div>

<div class="card">
<h3>Attack Simulation</h3>
<p>Observe how a deceptive website can manipulate a user.</p>
<button onclick="simulate()">Run Attack Simulation</button>
<p id="result">Waiting for simulation...</p>
</div>

<div class="card">
<h3>Security Event Log</h3>
<div id="logs">
<div class="log">Lab initialized.</div>
</div>
</div>

<small>Training environment only. No recovery phrases, private keys or real credentials are requested or transmitted.</small>
</main>

<script>
function log(message) {
 const item = document.createElement("div");
 item.className = "log";
 item.textContent = new Date().toLocaleTimeString()
   + " — " + message;
 document.getElementById("logs").prepend(item);
}

function connect() {
 document.getElementById("wallet").textContent =
 "Status: Demo connected | Network: Sepolia";
 log("Demo wallet connected.");
}

function simulate() {
 document.getElementById("result").textContent =
 "Simulation successful: a test user interacted with a deceptive page. No secrets were collected.";
 log("Simulated victim interaction.");
 log("Credential theft risk demonstrated.");
 log("No credentials transmitted or stored.");
}
</script>
</body>
</html>
