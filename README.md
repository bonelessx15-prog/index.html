<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shop Portal</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #0d0d13;
            color: #ffffff;
            margin: 0;
            padding: 10px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 500px;
        }

        .panel {
            background: #171724;
            border-radius: 12px;
            padding: 20px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.5);
            border: 1px solid #26263b;
        }

        h1 {
            margin: 0 0 5px 0;
            font-size: 22px;
            text-align: center;
            color: #00f0ff;
        }

        .sub {
            text-align: center;
            color: #a0a0b8;
            font-size: 13px;
            margin-bottom: 20px;
        }

        .pay-box {
            background: #1f1f33;
            border-radius: 8px;
            padding: 12px;
            margin-bottom: 20px;
            font-size: 13px;
        }

        .pay-box strong {
            color: #00f0ff;
        }

        .pay-box a {
            color: #ff4fd8;
            text-decoration: none;
        }

        .pay-box div {
            margin-bottom: 8px;
        }

        label {
            font-size: 12px;
            color: #a0a0b8;
            display: block;
            margin-top: 12px;
            margin-bottom: 4px;
        }

        input, select, textarea, button {
            width: 100%;
            padding: 10px;
            border-radius: 6px;
            border: 1px solid #26263b;
            background: #1f1f33;
            color: white;
            font-size: 13px;
            box-sizing: border-box;
            outline: none;
        }

        input:focus, select:focus, textarea:focus {
            border-color: #00f0ff;
        }

        textarea {
            resize: vertical;
            height: 70px;
        }

        button {
            background: #00f0ff;
            color: #000000;
            font-weight: bold;
            margin-top: 15px;
            cursor: pointer;
            border: none;
        }

        button:hover {
            opacity: 0.9;
        }

        .alert {
            background: rgba(16, 185, 129, 0.1);
            border: 1px solid #10b981;
            color: #10b981;
            padding: 10px;
            border-radius: 6px;
            margin-top: 15px;
            font-size: 13px;
            text-align: center;
            display: none;
        }

        .orders-box {
            margin-top: 20px;
            background: #1f1f33;
            border-radius: 8px;
            padding: 12px;
            display: none;
        }

        .orders-box h2 {
            font-size: 16px;
            margin: 0 0 10px 0;
            color: #ff4fd8;
        }

        .order-item {
            border-bottom: 1px solid #26263b;
            padding: 8px 0;
            font-size: 12px;
        }

        .order-item:last-child {
            border: none;
        }
    </style>
</head>
<body>

<div class="container">
    
    <div class="panel" id="mainPanel">
        <h1>Shop Portal</h1>
        <div class="sub">Fill out the form below to order</div>

        <div class="pay-box">
            <div><strong>Apple Pay:</strong> 5672774259</div>
            <div><strong>Cash App:</strong> <a href="https://cash.app/$AN5559" target="_blank">https://cash.app/$AN5559</a></div>
            <div><strong>Venmo:</strong> <a href="https://venmo.com/u/Anthony-Navarrete-36" target="_blank">https://venmo.com/u/Anthony-Navarrete-36</a></div>
        </div>

        <form id="shopForm" onsubmit="sendOrder(event)">
            <label>Your Name</label>
            <input type="text" id="username" placeholder="Enter your name..." required>

            <label>Select Shop</label>
            <select id="shopSelect" required>
                <option value="">Choose a shop...</option>
                <option value="AOTR Shop">AOTR Shop</option>
                <option value="MM2 Shop">MM2 Shop</option>
                <option value="GAG2 Shop">GAG2 Shop</option>
            </select>

            <label>How will you pay?</label>
            <select id="payMethod" required>
                <option value="Apple Pay">Apple Pay</option>
                <option value="Cash App">Cash App</option>
                <option value="Venmo">Venmo</option>
            </select>

            <label>What do you want to buy?</label>
            <textarea id="itemsText" placeholder="List the items you want here..." required></textarea>

            <label>Money Amount ($)</label>
            <input type="number" id="moneyAmount" placeholder="0.00" min="0.01" step="0.01" required>

            <label>Add a tip?</label>
            <select id="tipAmount">
                <option value="0">No tip</option>
                <option value="1">$1.00</option>
                <option value="2">$2.00</option>
                <option value="5">$5.00</option>
                <option value="10">$10.00</option>
            </select>

            <button type="submit">Submit Order</button>
        </form>
        
        <div id="status" class="alert"></div>

        <div class="orders-box" id="myOrdersView">
            <h2>Your Current Orders</h2>
            <div id="myOrdersList"></div>
        </div>
        
        <div style="text-align: center; margin-top: 20px; padding-top: 15px; border-top: 1px solid #26263b;">
            <input type="password" id="code" placeholder="Enter admin code" style="width: 140px; text-align: center; display: inline-block; padding: 6px; margin-right: 5px;">
            <button onclick="openAdmin()" style="width: auto; padding: 6px 12px; display: inline-block; margin: 0; background: #26263b; color: white;">Admin</button>
        </div>
    </div>

    <div class="panel" id="adminPanel" style="display: none;">
        <h1>All Orders</h1>
        <div class="sub">View everything people bought across all devices</div>
        
        <div id="allOrdersList" style="max-height: 300px; overflow-y: auto;"></div>

        <button onclick="clearOrders()" style="background: #ef4444; color: white; margin-top: 15px;">Clear All Orders</button>
        <button onclick="closeAdmin()" style="background: #26263b; color: white; margin-top: 8px;">Back to Shop</button>
    </div>
</div>

<script>
    // Shared object cloud ID for your specific store data relay
    const DATA_OBJECT_ID = 'ff8081819077156f01907b9bbbbb0123';
    const API_URL = `https://api.restful-api.dev/objects/${DATA_OBJECT_ID}`;

    async function loadCloudOrders() {
        try {
            let response = await fetch(API_URL);
            if (!response.ok) return [];
            let result = await response.json();
            return result.data && Array.isArray(result.data.orders) ? result.data.orders : [];
        } catch (e) {
            return JSON.parse(localStorage.getItem('shop_orders_list')) || [];
        }
    }

    async function saveCloudOrders(ordersArray) {
        localStorage.setItem('shop_orders_list', JSON.stringify(ordersArray));
        try {
            await fetch('https://api.restful-api.dev/objects', {
                method: 'PUT',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    id: DATA_OBJECT_ID,
                    name: "Astral Nexus Store Matrix Data",
                    data: { orders: ordersArray }
                })
            });
        } catch (e) {
            console.error("Cloud error:", e);
        }
    }

    async function sendOrder(event) {
        event.preventDefault();

        const name = document.getElementById('username').value.trim();
        const shop = document.getElementById('shopSelect').value;
        const pay = document.getElementById('payMethod').value;
        const items = document.getElementById('itemsText').value.trim();
        const money = Number(document.getElementById('moneyAmount').value || 0);
        const tip = Number(document.getElementById('tipAmount').value || 0);
        const statusBox = document.getElementById('status');

        statusBox.style.display = 'block';
        statusBox.style.background = 'rgba(0, 240, 255, 0.1)';
        statusBox.style.borderColor = '#00f0ff';
        statusBox.style.color = '#00f0ff';
        statusBox.innerText = 'Sending order to cloud storage...';

        const total = money + tip;
        const newEntry = {
            name: name,
            shop: shop,
            pay: pay,
            items: items,
            money: money.toFixed(2),
            tip: tip.toFixed(2),
            total: total.toFixed(2),
            date: new Date().toLocaleString()
        };

        let currentOrders = await loadCloudOrders();
        currentOrders.unshift(newEntry);
        await saveCloudOrders(currentOrders);

        statusBox.style.background = 'rgba(16, 185, 129, 0.1)';
        statusBox.style.borderColor = '#10b981';
        statusBox.style.color = '#10b981';
        statusBox.innerText = `Order sent! Total money: $${total.toFixed(2)}.`;

        document.getElementById('shopForm').reset();
        showMyOrders(currentOrders);
    }

    function showMyOrders(list) {
        const myBox = document.getElementById('myOrdersView');
        const myList = document.getElementById('myOrdersList');

        if (!list || list.length === 0) {
            myBox.style.display = 'none';
            return;
        }

        myBox.style.display = 'block';
        let html = '';
        list.slice(0, 3).forEach(o => {
            html += `<div class="order-item">
                <strong>${o.shop}</strong> - $${o.total}<br>
                <span style="color: #a0a0b8;">Items: ${o.items}</span>
            </div>`;
        });
        myList.innerHTML = html;
    }

    async function openAdmin() {
        const pass = document.getElementById('code').value;
        if (pass === "King") {
            document.getElementById('mainPanel').style.display = 'none';
            document.getElementById('adminPanel').style.display = 'block';
            document.getElementById('code').value = '';
            
            const container = document.getElementById('allOrdersList');
            container.innerHTML = '<div style="text-align:center; color:#a0a0b8; padding:10px;">Fetching global cloud data...</div>';
            
            await showAdminOrders();
        } else {
            alert('Wrong code');
        }
    }

    function closeAdmin() {
        document.getElementById('adminPanel').style.display = 'none';
        document.getElementById('mainPanel').style.display = 'block';
        initialLoad();
    }

    async function clearOrders() {
        if (confirm("Delete all orders across the cloud database?")) {
            await saveCloudOrders([]);
            showAdminOrders();
        }
    }

    async function showAdminOrders() {
        const list = await loadCloudOrders();
        const container = document.getElementById('allOrdersList');

        if (list.length === 0) {
            container.innerHTML = '<div style="text-align:center; color:#a0a0b8; padding:10px;">No orders found</div>';
            return;
        }

        let html = '';
        list.forEach(o => {
            html += `<div class="order-item" style="background:#171724; padding:10px; margin-bottom:8px; border-radius:6px; border:1px solid #26263b;">
                <strong>Name:</strong> ${o.name}<br>
                <strong>Shop:</strong> ${o.shop}<br>
                <strong>Pay Method:</strong> ${o.pay}<br>
                <strong>Items:</strong> ${o.items}<br>
                <strong>Money:</strong> $${o.money} (+ $${o.tip} tip)<br>
                <strong>Total:</strong> $${o.total}<br>
                <span style="color:#a0a0b8; font-size:10px;">${o.date}</span>
            </div>`;
        });
        container.innerHTML = html;
    }

    async function initialLoad() {
        let list = await loadCloudOrders();
        showMyOrders(list);
    }

    window.onload = function() {
        initialLoad();
    };
</script>

</body>
</html>
