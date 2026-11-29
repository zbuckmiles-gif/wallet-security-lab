


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Wallet Security Lab</title>
<style>
body {
  background:#0b1220;color:#e5e7eb;
  font-family:Arial,sans-serif;padding:20px;
}
main {max-width:480px;margin:25px auto}
.card {
  background:#172235;padding:20px;
  border-radius:14px;margin:16px 0;
}
h1 {color:#60a5fa}
input,select {
  box-sizing:border-box;width:100%;
  padding:13px;margin:10px 0;
  border-radius:8px;border:1px solid #64748b;
  background:#0b1220;color:white;
}
button {
  width:100%;padding:14px;margin:8px 0;
  border:0;border-radius:8px;
  background:#2563eb;color:white;font-size:16px;
}
.notice {color:#fbbf24;font-size:13px}
.log {
  background:#0b1220;padding:12px;
  border-radius:8px;margin-top:8px;font-size:13px;
}
#result {line-height:1.6}
</style>
</head>
<body>
<main>
<h1>Wallet Security Lab</h1>
<p>Interactive phishing-awareness training</p>

<div class="card">
<h3>1. Choose a wallet scenario</h3>
<select id="wallet">
<option>Trust Wallet</option>
<option>MetaMask</option>
<option>Coinbase Wallet</option>
<option>Other wallet</option>
</select>
<button onclick="openScenario()">Open simulation</button>
<p id="scenario">No scenario selected.</p>
</div>

<div class="card" id="test" hidden>
<h3>2. Test credential scenario</h3>
<p>Enter a harmless demo code. Never enter a recovery phrase.</p>
<input id="demoCode"
placeholder="DEMO-ONLY-123"
autocomplete="off">
<button onclick="runTest()">Submit demo code</button>
<div id="result"></div>
</div>

<div class="card">
<h3>3. Attack analysis</h3>
<p id="analysis">Waiting for a test.</p>
</div>

<div class="card">
<h3>Security event log</h3>
<div id="logs">
<div class="log">Training lab initialized.</div>
</div>
</div>

<p class="notice">
SIMULATION ONLY. No wallet is connected.
No recovery phrases or private keys are requested,
transmitted or stored.
</p>
</main>

<script>
let selectedWallet = "";

function log(message) {
 const item = document.createElement("div");
 item.className = "log";
 item.textContent = new Date().toLocaleTimeString()
   + " — " + message;
 document.getElementById("logs").prepend(item);
}

function openScenario() {
 selectedWallet = document.getElementById("wallet").value;
 document.getElementById("scenario").textContent =
   selectedWallet + " educational scenario opened.";
 document.getElementById("test").hidden = false;
 document.getElementById("result").textContent = "";
 log("Opened " + selectedWallet + " training scenario.");
}

function runTest() {
 const code = document.getElementById("demoCode").value.trim();

 if (code !== "DEMO-ONLY-123") {
   document.getElementById("result").textContent =
     "Use the training code DEMO-ONLY-123.";
   return;
 }

 document.getElementById("result").textContent =
   "SIMULATION SUCCESSFUL: The test code was accepted by the training exercise.";

 document.getElementById("analysis").textContent =
   "A deceptive page could exploit trust in a familiar wallet brand. " +
   "A real recovery phrase submitted to an attacker could compromise the wallet. " +
   "This exercise accepted only a harmless test code.";

 log("Demo code accepted.");
 log("Simulated credential-exposure scenario completed.");
 log("No secrets transmitted or stored.");
}
</script>
</body>
</html>
