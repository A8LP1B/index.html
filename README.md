# index.html
index.html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>旅遊行程與費用規劃工具</title>
    <style>
        body { font-family: sans-serif; max-width: 800px; margin: 20px auto; padding: 20px; background: #f4f7f6; }
        .card { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        .input-group { margin-bottom: 10px; }
        input { padding: 8px; margin-right: 5px; border: 1px solid #ddd; border-radius: 4px; }
        button { padding: 8px 15px; background: #28a745; color: white; border: none; border-radius: 4px; cursor: pointer; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border-bottom: 1px solid #ddd; padding: 12px; text-align: left; }
        .total { font-size: 1.2em; font-weight: bold; color: #d9534f; margin-top: 20px; }
    </style>
</head>
<body>

<div class="card">
    <h2>我的旅遊行程表</h2>
    
    <div class="input-group">
        <input type="text" id="activity" placeholder="行程名稱 (例如：東京鐵塔)">
        <input type="text" id="transport" placeholder="交通方式 (例如：地鐵)">
        <input type="number" id="cost" placeholder="費用 (TWD)">
        <button onclick="addItem()">加入行程</button>
    </div>

    <table>
        <thead>
            <tr>
                <th>行程</th>
                <th>交通方式</th>
                <th>費用 (TWD)</th>
            </tr>
        </thead>
        <tbody id="itineraryBody">
            <!-- 這裡會由 JS 動態產生 -->
        </tbody>
    </table>

    <div class="total">總交通預算：NT$ <span id="totalCost">0</span></div>
</div>

<script>
    let total = 0;

    function addItem() {
        const activity = document.getElementById('activity').value;
        const transport = document.getElementById('transport').value;
        const cost = parseFloat(document.getElementById('cost').value);

        if (!activity || isNaN(cost)) {
            alert("請填寫完整資訊");
            return;
        }

        // 新增表格列
        const tableBody = document.getElementById('itineraryBody');
        const row = tableBody.insertRow();
        row.innerHTML = `<td>${activity}</td><td>${transport}</td><td>${cost}</td>`;

        // 更新總計
        total += cost;
        document.getElementById('totalCost').innerText = total;

        // 清空輸入框
        document.getElementById('activity').value = '';
        document.getElementById('transport').value = '';
        document.getElementById('cost').value = '';
    }
</script>

</body>
</html>
