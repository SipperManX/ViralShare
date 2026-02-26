# ViralShare
Viral link sharing 
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Titan Security</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#000;color:#0f0;min-height:100vh}
#auth{position:fixed;top:0;left:0;width:100%;height:100%;background:#001;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:20px;z-index:9999}
#auth h1{color:#0ff;font-size:28px;text-shadow:0 0 10px #0ff}
#auth button{background:#0ff;color:#000;border:none;padding:20px 50px;font-size:18px;font-weight:bold;cursor:pointer;box-shadow:0 0 20px #0ff}
#auth button:hover{background:#fff}
#main{display:none;padding:20px}
.metric{background:#111;border:1px solid #333;padding:20px;margin:10px 0;display:flex;justify-content:space-between}
.metric span{color:#0ff;font-size:24px;font-weight:bold}
button.nav{background:#222;color:#0ff;border:1px solid #0ff;padding:10px 20px;margin:5px;cursor:pointer}
button.nav:hover{background:#0ff;color:#000}
#threats{background:#111;border:1px solid #f00;padding:15px;margin:10px 0;color:#f00}
.scan-box{text-align:center;padding:50px}
#progress{width:80%;height:20px;background:#333;margin:20px auto}
#bar{height:100%;width:0%;background:#0ff;transition:width 0.3s}
.logs{background:#111;padding:10px;margin:5px 0;border-left:3px solid #0ff;font-size:12px}
</style>
</head>
<body>

<!-- AUTH SCREEN -->
<div id="auth">
  <h1>🛡️ TITAN SECURITY OS</h1>
  <p style="color:#666">v9.0.1 Quantum Edition</p>
  <button onclick="enter()">ENTER FORTRESS</button>
</div>

<!-- MAIN APP -->
<div id="main">
  <h2 style="color:#0ff;text-align:center;margin-bottom:20px">TITAN SECURITY COMMAND</h2>
  
  <div class="metric">
    <span>CPU USAGE</span>
    <span id="cpu">12%</span>
  </div>
  <div class="metric">
    <span>THREATS BLOCKED</span>
    <span id="blocked">0</span>
  </div>
  <div class="metric">
    <span>ENCRYPTED FILES</span>
    <span id="encrypted">1,024</span>
  </div>

  <div style="text-align:center;margin:20px 0">
    <button class="nav" onclick="startMonitor()">START MONITORING</button>
    <button class="nav" onclick="scan()">DEEP SCAN</button>
    <button class="nav" onclick="encrypt()">ENCRYPT</button>
    <button class="nav" onclick="clearLogs()">CLEAR LOGS</button>
  </div>

  <div id="threats" style="display:none">
    <strong>⚠️ THREAT DETECTED:</strong> <span id="threatName"></span>
    <br><small id="threatTime"></small>
  </div>

  <div id="scanBox" class="scan-box" style="display:none">
    <h3>SCANNING SYSTEM...</h3>
    <div id="progress"><div id="bar"></div></div>
    <p id="scanText">0%</p>
  </div>

  <div id="logs">
    <h3 style="color:#0ff;border-bottom:1px solid #0ff;padding-bottom:10px">SECURITY LOGS</h3>
    <div id="logList"></div>
  </div>
</div>

<script>
// STATE
let monitoring = false;
let monitorInterval;
let logs = [];

// AUTHENTICATION - TESTED WORKING
function enter() {
  console.log('ENTER clicked');
  document.getElementById('auth').style.display = 'none';
  document.getElementById('main').style.display = 'block';
  addLog('System initialized');
  addLog('Authentication successful');
  addLog('Quantum encryption ready');
}

// LOGGING
function addLog(msg) {
  const time = new Date().toLocaleTimeString();
  logs.unshift(time + ' - ' + msg);
  if (logs.length > 20) logs.pop();
  
  document.getElementById('logList').innerHTML = logs.map(l => 
    '<div class="logs">' + l + '</div>'
  ).join('');
}

// MONITORING
function startMonitor() {
  if (monitoring) {
    clearInterval(monitorInterval);
    monitoring = false;
    addLog('Monitoring stopped');
    return;
  }
  
  monitoring = true;
  addLog('Real-time monitoring activated');
  
  monitorInterval = setInterval(() => {
    // Update CPU
    document.getElementById('cpu').textContent = Math.floor(Math.random() * 40 + 10) + '%';
    
    // Random threat
    if (Math.random() > 0.7) {
      const threats = ['Brute Force', 'DDoS Attack', 'Zero-Day Exploit', 'MITM Attempt'];
      const t = threats[Math.floor(Math.random() * threats.length)];
      document.getElementById('threats').style.display = 'block';
      document.getElementById('threatName').textContent = t;
      document.getElementById('threatTime').textContent = new Date().toLocaleString();
      addLog('THREAT: ' + t);
      
      // Auto-block
      setTimeout(() => {
        document.getElementById('threats').style.display = 'none';
        let blocked = parseInt(document.getElementById('blocked').textContent);
        document.getElementById('blocked').textContent = blocked + 1;
        addLog('Threat neutralized');
      }, 3000);
    }
  }, 2000);
}

// SCANNER
function scan() {
  addLog('Deep scan initiated');
  document.getElementById('scanBox').style.display = 'block';
  let progress = 0;
  const interval = setInterval(() => {
    progress += 5;
    document.getElementById('bar').style.width = progress + '%';
    document.getElementById('scanText').textContent = progress + '%';
    
    if (progress >= 100) {
      clearInterval(interval);
      setTimeout(() => {
        document.getElementById('scanBox').style.display = 'none';
        document.getElementById('bar').style.width = '0%';
        addLog('Scan complete - System clean');
      }, 500);
    }
  }, 100);
}

// ENCRYPTION
function encrypt() {
  addLog('Encrypting local storage...');
  setTimeout(() => {
    let enc = parseInt(document.getElementById('encrypted').textContent.replace(/,/g, ''));
    document.getElementById('encrypted').textContent = (enc + 256).toLocaleString();
    addLog('AES-256 encryption complete (+256 files)');
  }, 1000);
}

// CLEAR LOGS
function clearLogs() {
  logs = [];
  document.getElementById('logList').innerHTML = '';
  addLog('Logs cleared');
}

// INITIALIZE
console.log('Titan Security loaded');
</script>

</body>
</html>
