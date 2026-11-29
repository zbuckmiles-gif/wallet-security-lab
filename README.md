
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Wallet Security Lab</title>
<style>
body {
  margin: 0;
  padding: 25px;
  background: #101827;
  color: white;
  font-family: Arial, sans-serif;
}
main {
  max-width: 420px;
  margin: 50px auto;
  padding: 25px;
  background: #1e293b;
  border-radius: 16px;
}
h1 { color: #60a5fa; }
button {
  width: 100%;
  padding: 14px;
  margin-top: 15px;
  border: 0;
  border-radius: 8px;
  background: #2563eb;
  color: white;
  font-size: 16px;
}
input {
  box-sizing: border-box;
  width: 100%;
  padding: 13px;
  margin-top: 12px;
  border-radius: 8px;
  border: 1px solid #64748b;
}
#result { margin-top: 20px; line-height: 1.6; }
.notice { color: #fbbf24; font-size: 13px; }
</style>
</head>
<body>
<main>
<h1>Wallet Security Lab</h1>
<p>Educational phishing simulation</p>
<p class="notice">Use dummy information only. Never enter a real recovery phrase.</p>
<button onclick="startDemo()">Start simulation</button>
<div id="result"></div>
</main>
<script>
function startDemo() {
 document.getElementById("result").innerHTML = `
 <h3>Simulated attack successful</h3>
 <p>A fake wallet page has persuaded a test user to submit dummy credentials.</p>
 <p><strong>Result:</strong> The simulation demonstrates how a deceptive page can expose wallet credentials.</p>
 <p><strong>Real-world lesson:</strong> A genuine recovery phrase can give an attacker control of a wallet.</p>
 <p>No credentials were collected, transmitted or stored.</p>`;
}
</script>
</body>
</html>

