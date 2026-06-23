<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Astral Admin Dashboard</title>

    <style>
        :root {
            --bg-color: #0b0b0f;
            --card-bg: #1c1c25;
            --accent-color: #ff4fd8;
            --text-color: #ffffff;
            --text-muted: #a0a0b0;
            --success: #22c55e;
            --danger: #ef4444;
            --input-bg: #2a2a35;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 1100px;
            padding: 20px;
            box-sizing: border-box;
        }

        /* Auth Box (Centered Screen) */
        .auth-box {
            max-width: 420px;
            margin: auto;
            background: var(--card-bg);
            padding: 40px 30px;
            border-radius: 16px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.7);
            text-align: center;
        }

        .auth-box h1 {
            margin-bottom: 25px;
            font-size: 28px;
        }

        /* Form elements */
        input, button, select {
            width: 100%;
            padding: 14px;
            margin: 10px 0;
            border-radius: 8px;
            border: none;
            box-sizing: border-box;
            font-size: 15px;
            outline: none;
        }

        input, select {
            background: var(--input-bg);
            color: white;
            transition: border 0.2s;
            border: 2px solid transparent;
        }

        input:focus {
            border-color: var(--accent-color);
        }

        button {
            background: var(--accent-color);
            color: white;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.1s, opacity 0.2s;
        }

        button:hover { opacity: 0.9; }
        button:active { transform: scale(0.98); }
        button.secondary { background: #3a3a4a; }

        .toggle-link {
            color: var(--accent-color);
            cursor: pointer;
            text-decoration: none;
            display: inline-block;
            margin-top: 15px;
            font-size: 14px;
        }

        /* Layout Main Panels */
        .main-panel {
            background: var(--card-bg);
            border-radius: 16px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            text-align: left;
        }

        .panel-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--input-bg);
            padding-bottom: 20px;
            margin-bottom: 25px;
            flex-wrap: wrap;
            gap: 15px;
        }

        .panel-header h1 { margin: 0; font-size: 26px; }

        /* Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid var(--input-bg);
            padding: 20px;
            border-radius: 12px;
            text-align: center;
        }

        .stat-card h3 {
            margin: 0 0 10px 0;
            color: var(--text-muted);
            font-size: 13px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .stat-card p {
            font-size: 32px;
            font-weight: bold;
            margin: 0;
            color: var(--accent-color);
        }

        /* Content Sections */
        .dashboard-section {
            margin-top: 30px;
        }

        .dashboard-section h2 {
            font-size: 20px;
            margin-bottom: 15px;
            color: var(--text-muted);
        }

        /* Tables styling */
        .table-container {
            overflow-x: auto;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 8px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 14px;
            border-bottom: 1px solid var(--input-bg);
            font-size: 15px;
        }

        th {
            background: rgba(255, 255, 255, 0.02);
            color: var(--text-muted);
            font-weight: 600;
        }

        /* Badges */
        .badge {
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 12px;
            font-weight: bold;
            text-transform: uppercase;
        }
        .badge-in { background: rgba(34, 197, 94, 0.15); color: var(--success); }
        .badge-out { background: rgba(239, 68, 68, 0.15); color: var(--danger); }
    </style>
</head>
<body>

<div class="container">

    <div class="auth-box" id="authBox">
        <div id="loginForm">
            <h1>🌌 Astral Login</h1>
            <input id="user" placeholder="Username">
            <input id="pass" type="password" placeholder="Password">
            <button onclick="login()">Login</button>
            <br>
            <span class="toggle-link" onclick="toggleAuth(true)">Don't have an account? Sign Up</span>
        </div>

        <div id="registerForm" style="display: none;">
            <h1>🚀 Create Account</h1>
            <input id="regUser" placeholder="Choose Username">
            <input id="regPass" type="password" placeholder="Choose Password">
            <select id="regRole">
                <option value="staff">Staff Member</option>
                <option value="admin">Administrator</option>
            </select>
            <button onclick="register()">Register Profile</button>
            <br>
            <span class="toggle-link" onclick="toggleAuth(false)">Already have an account? Log In</span>
        </div>
    </div>

    <div class="main-panel" id="staffPanel" style="display:none;">
        <div class="panel-header">
            <div>
                <h1 id="welcomeUser">Welcome, Staff</h1>
                <p id="staffStatus" style="color: var(--text-muted); margin: 5px 0 0 0; font-size: 14px;">Status: Clocked Out</p>
            </div>
            <button class="secondary" onclick="logout()" style="width: auto; padding: 10px 20px;">Log Out</button>
        </div>

        <div style="max-width: 400px; margin: 0 auto 40px auto; text-align: center;">
            <div id="clockInArea">
                <button onclick="clockIn()" style="background-color: var(--success); padding: 16px; font-size: 18px;">✅ Start Shift (Clock In)</button>
            </div>

            <div id="clockOutArea" style="display: none;">
                <label style="display:block; text-align:left; margin-bottom:5px; color:var(--text-muted); font-size:14px;">Shift End Sales Report ($):</label>
                <input id="sales" type="number" placeholder="Enter revenue total..." min="0">
                <button onclick="clockOut()" style="background-color: var(--danger); padding: 16px; font-size: 18px;">❌ End Shift (Clock Out)</button>
            </div>
            <h3 id="staffResult" style="margin-top: 20px; color: var(--accent-color);"></h3>
        </div>

        <div class="dashboard-section">
            <h2>Your Recent Shifts</h2>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Action</th>
                            <th>Timestamp</th>
                            <th>Sales Reported</th>
                        </tr>
                    </thead>
                    <tbody id="staffPersonalLogs"></tbody>
                </table>
            </div>
        </div>
    </div>

    <div class="main-panel" id="adminPanel" style="display:none;">
        <div class="panel-header">
            <h1>🌌 Astral Admin Control Deck</h1>
            <button class="secondary" onclick="logout()" style="width: auto; padding: 10px 20px;">Log Out</button>
        </div>

        <div class="stats-grid">
            <div class="stat-card">
                <h3>Total Gross Revenue</h3>
                <p id="totalSales">$0</p>
            </div>
            <div class="stat-card">
                <h3>Staff On Shift</h3>
                <p id="activeStaff">0</p>
            </div>
            <div class="stat-card">
                <h3>Database Accounts</h3>
                <p id="totalAccounts">3</p>
            </div>
        </div>

        <div class="dashboard-section">
            <h2>🏆 Revenue Leaderboard</h2>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Rank</th>
                            <th>Staff Username</th>
                            <th>Total Sales Generated</th>
                        </tr>
                    </thead>
                    <tbody id="leaderboard"></tbody>
                </table>
            </div>
        </div>

        <div class="dashboard-section">
            <h2>📝 Live System Audit Logs</h2>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Employee</th>
                            <th>Action Event</th>
                            <th>Timestamp</th>
                            <th>Shift Sales</th>
                        </tr>
                    </thead>
                    <tbody id="logs"></tbody>
                </table>
            </div>
        </div>
    </div>

</div>

<script>
// Load Database structures safely from LocalStorage, or load defaults if empty
let accounts = JSON.parse(localStorage.getItem('astral_accounts'));

if (!accounts) {
    accounts = {
        "BonelessYTX": {password:"Kingbonex15", role:"admin"},
        "Astral": {password:"Benny1007", role:"admin"},
        "Staff1": {password:"1234", role:"staff"},
        "Staff2": {password:"1234", role:"staff"}
    };
    localStorage.setItem('astral_accounts', JSON.stringify(accounts));
}

// Ensure the specific request login details are forcefully updated into local storage
if(accounts && (!accounts["BonelessYTX"] || accounts["BonelessYTX"].password !== "Kingbonex15")) {
    accounts["BonelessYTX"] = {password:"Kingbonex15", role:"admin"};
    localStorage.setItem('astral_accounts', JSON.stringify(accounts));
}

let logs = JSON.parse(localStorage.getItem('astral_logs')) || [];
let salesData = JSON.parse(localStorage.getItem('astral_sales')) || {};
let activeUsersArray = JSON.parse(localStorage.getItem('astral_active')) || [];
let activeUsers = new Set(activeUsersArray);

let currentUser = "";
let currentRole = "";

// Helper to save all states to localStorage
function saveToLocalStorage() {
    localStorage.setItem('astral_accounts', JSON.stringify(accounts));
    localStorage.setItem('astral_logs', JSON.stringify(logs));
    localStorage.setItem('astral_sales', JSON.stringify(salesData));
    localStorage.setItem('astral_active', JSON.stringify(Array.from(activeUsers)));
}

function toggleAuth(showRegister) {
    document.getElementById("loginForm").style.display = showRegister ? "none" : "block";
    document.getElementById("registerForm").style.display = showRegister ? "block" : "none";
}

function register() {
    let u = document.getElementById("regUser").value.trim();
    let p = document.getElementById("regPass").value.trim();
    let r = document.getElementById("regRole").value;

    if (!u || !p) {
        alert("Please enter both a username and password.");
        return;
    }
    if (accounts[u]) {
        alert("This username already exists.");
        return;
    }

    accounts[u] = { password: p, role: r };
    saveToLocalStorage();
    
    alert(`Registration Successful! You can now log into your account: ${u}`);
    document.getElementById("regUser").value = "";
    document.getElementById("regPass").value = "";
    toggleAuth(false);
}

function login(){
    let u = document.getElementById("user").value.trim();
    let p = document.getElementById("pass").value;

    if(accounts[u] && accounts[u].password === p){
        currentUser = u;
        currentRole = accounts[u].role;

        document.getElementById("authBox").style.display = "none";

        if(currentRole === "admin"){
            document.getElementById("adminPanel").style.display = "block";
            updateAdminDashboard();
        } else {
            document.getElementById("staffPanel").style.display = "block";
            document.getElementById("welcomeUser").innerText = "Welcome, " + u;
            document.getElementById("staffResult").innerText = "";
            document.getElementById("sales").value = "";
            updateStaffPanel();
        }
    } else {
        alert("Wrong username or password combination.");
    }
}

function logout() {
    currentUser = "";
    currentRole = "";
    document.getElementById("user").value = "";
    document.getElementById("pass").value = "";
    document.getElementById("staffPanel").style.display = "none";
    document.getElementById("adminPanel").style.display = "none";
    document.getElementById("authBox").style.display = "block";
}

function updateStaffPanel() {
    const statusText = document.getElementById("staffStatus");
    if (activeUsers.has(currentUser)) {
        document.getElementById("clockInArea").style.display = "none";
        document.getElementById("clockOutArea").style.display = "block";
        statusText.innerText = "Status: Currently On Shift 🟢";
        statusText.style.color = "var(--success)";
    } else {
        document.getElementById("clockInArea").style.display = "block";
        document.getElementById("clockOutArea").style.display = "none";
        statusText.innerText = "Status: Clocked Out 🔴";
        statusText.style.color = "var(--text-muted)";
    }

    // Render individual user history table
    let personalHTML = "";
    const userLogs = logs.filter(l => l.user === currentUser);
    userLogs.forEach(l => {
        let badg = l.type === "CLOCK IN" ? "badge-in" : "badge-out";
        personalHTML += `
        <tr>
            <td><span class="badge ${badg}">${l.type}</span></td>
            <td>${l.time}</td>
            <td>${l.sales !== null ? ("$" + l.sales) : "-"}</td>
        </tr>`;
    });
    document.getElementById("staffPersonalLogs").innerHTML = personalHTML || "<tr><td colspan='3'>No history found.</td></tr>";
}

function clockIn(){
    if(activeUsers.has(currentUser)) return;

    activeUsers.add(currentUser);
    logs.unshift({user: currentUser, type: "CLOCK IN", time: new Date().toLocaleString(), sales: null});
    
    saveToLocalStorage();
    document.getElementById("staffResult").innerHTML = "Shift started securely!";
    updateStaffPanel();
}

function clockOut(){
    if(!activeUsers.has(currentUser)) return;

    let s = Number(document.getElementById("sales").value || 0);
    if(s < 0) {
        alert("Sales input metrics cannot be below 0.");
        return;
    }

    if(!salesData[currentUser]) salesData[currentUser] = 0;
    salesData[currentUser] += s;

    activeUsers.delete(currentUser);
    logs.unshift({user: currentUser, type: "CLOCK OUT", time: new Date().toLocaleString(), sales: s});

    saveToLocalStorage();
    document.getElementById("staffResult").innerHTML = `Shift concluded. Submitted Sales: $${s}`;
    document.getElementById("sales").value = "";
    updateStaffPanel();
}

function updateAdminDashboard(){
    let total = 0;
    for(let i in salesData){
        total += salesData[i];
    }
    document.getElementById("totalSales").innerText = "$" + total;
    document.getElementById("activeStaff").innerText = activeUsers.size;
    document.getElementById("totalAccounts").innerText = Object.keys(accounts).length;

    // Render Admin Audit Trail logs
    let logHTML = "";
    logs.forEach(l => {
        let badg = l.type === "CLOCK IN" ? "badge-in" : "badge-out";
        logHTML += `
        <tr>
            <td><strong>${l.user}</strong></td>
            <td><span class="badge ${badg}">${l.type}</span></td>
            <td>${l.time}</td>
            <td>${l.sales !== null ? ("$" + l.sales) : "-"}</td>
        </tr>`;
    });
    document.getElementById("logs").innerHTML = logHTML || "<tr><td colspan='4'>No activity logged yet.</td></tr>";

    // Leaderboard
    let arr = [];
    for(let i in salesData){
        arr.push({name: i, sales: salesData[i]});
    }
    arr.sort((a, b) => b.sales - a.sales);

    let lb = "";
    arr.forEach((s, i) => {
        lb += `
        <tr>
            <td><strong>#${i + 1}</strong></td>
            <td>${s.name}</td>
            <td>$${s.sales}</td>
        </tr>`;
    });
    document.getElementById("leaderboard").innerHTML = lb || "<tr><td colspan='3'>No sales metrics reported.</td></tr>";
}
</script>

</body>
</html>
