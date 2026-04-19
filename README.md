<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>四國旅遊交通規劃助手</title>
    <style>
        body { font-family: -apple-system, sans-serif; max-width: 600px; margin: 20px auto; padding: 15px; background: #eef2f7; }
        .card { background: white; padding: 20px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); margin-bottom: 20px; }
        h2, h3 { color: #004098; margin-top: 0; } /* 華航與四國藍色系 */
        .section { margin-bottom: 20px; padding: 15px; border: 1px solid #ddd; border-radius: 8px; }
        input, select { width: 100%; padding: 10px; margin: 8px 0; border: 1px solid #ccc; border-radius: 5px; box-sizing: border-box; }
        .btn-group { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
        button { padding: 12px; border: none; border-radius: 8px; font-weight: bold; cursor: pointer; transition: 0.3s; }
        .btn-primary { background: #1a73e8; color: white; }
        .btn-transport { background: #f8f9fa; color: #333; border: 1px solid #ddd; }
        .btn-china-airline { background: #004098; color: white; width: 100%; }
        .item { display: flex; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid #eee; }
        .total-box { margin-top: 20px; font-size: 1.2em; font-weight: bold; text-align: right; color: #d93025; }
    </style>
</head>
<body>

<div class="card">
    <h2>✈️ 交通串接與費用規劃</h2>
    
    <!-- 1. 華航快捷搜尋 -->
    <div class="section">
        <h3>1. 華航機票查詢</h3>
        <label>出發日</label>
        <input type="date" id="flightDate">
        <button class="btn-china-airline" onclick="searchFlight()">搜尋華航航班 (台北-高松)</button>
    </div>

    <!-- 2. 日本交通查詢 -->
    <div class="section">
        <h3>2. 四國交通工具</h3>
        <div class="btn-group">
            <button class="btn-transport" onclick="window.open('https://jr-shikoku.co.jp', '_blank')">JR 四國時刻表</button>
            <button class="btn-transport" onclick="window.open('https://tokubus.co.jp', '_blank')">德島巴士時刻表</button>
        </div>
        <p style="font-size: 12px; color: #666; margin-top: 10px;">*點擊將開啟官方即時時刻表頁面</p>
    </div>

    <!-- 3. 費用統計 -->
    <div class="section">
        <h3>3. 行程費用紀錄</h3>
        <input type="text" id="activity" placeholder="地點 (例：鳴門大橋)">
        <input type="number" id="cost" placeholder="費用 (TWD)">
        <button class="btn-primary" style="width: 100%;" onclick="addItem()">加入清單</button>
        
        <div id="listContainer" style="margin-top: 15px;"></div>
        <div class="total-box">總計：NT$ <span id="totalCost">0</span></div>
    </div>
</div>

<script>
    let itinerary = JSON.parse(localStorage.getItem('myTravelData')) || [];
    renderList();

    // 華航搜尋邏輯
    function searchFlight() {
        const date = document.getElementById('flightDate').value.replace(/-/g, '');
        if(!date) return alert("請選擇日期");
        // 帶入台北(TPE)到高松(TAK)的搜尋參數
        const url = `https://china-airlines.com{date}`;
        window.open(url, '_blank');
    }

    // 費用紀錄邏輯
    function addItem() {
        const activity = document.getElementById('activity').value;
        const cost = parseFloat(document.getElementById('cost').value);
        if (!activity || isNaN(cost)) return;

        itinerary.push({ activity, cost });
        localStorage.setItem('myTravelData', JSON.stringify(itinerary));
        renderList();
        document.getElementById('activity').value = '';
        document.getElementById('cost').value = '';
    }

    function renderList() {
        const container = document.getElementById('listContainer');
        let total = 0;
        container.innerHTML = itinerary.map(item => {
            total += item.cost;
            return `<div class="item"><span>${item.activity}</span><span class="cost">$${item.cost}</span></div>`;
        }).join('');
        document.getElementById('totalCost').innerText = total;
    }
</script>

</body>
</html>
