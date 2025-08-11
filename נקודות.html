<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Document</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background: #f2f2f2;
        direction: rtl;
        text-align: center;
        padding: 20px;
    }
    .player {
        background: white;
        padding: 20px;
        margin: 15px auto;
        width: 250px;
        border-radius: 15px;
        box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    h1 {
        margin-bottom: 10px;
        font-size: 24px;
        color: #333;
    }
    h2 {
        font-size: 32px;
        margin: 10px 0;
        color: #444;
    }
    button {
        border: none;
        padding: 10px 15px;
        margin: 5px;
        border-radius: 8px;
        font-size: 14px;
        cursor: pointer;
        transition: 0.3s;
    }
    .minus-p {
        background-color: #ff6b6b;
        color: white;
    }
    .minus-p:hover {
        background-color: #e74c3c;
    }
    .reset {
        background-color: #4ecdc4;
        color: white;
    }
    .reset:hover {
        background-color: #38b2ac;
    }
    .show-total {
        background-color: #ffa502;
        color: white;
    }
    .show-total:hover {
        background-color: #e67e22;
    }
    .total-display {
        margin-top: 10px;
        font-size: 16px;
        color: #666;
    }
    /* כפתור איפוס כללי */
    #reset-all-container {
        margin-top: 40px;
    }
    #reset-all-warning {
        font-size: 18px;
        color: #d9534f;
        margin-bottom: 5px;
    }
    #reset-all-btn {
        background-color: #d9534f;
        color: white;
        padding: 15px 30px;
        font-size: 18px;
        border-radius: 12px;
        cursor: pointer;
        border: none;
        transition: background-color 0.3s;
    }
    #reset-all-btn:hover {
        background-color: #c9302c;
    }
</style>
</head>
<body>

<div class="player" id="amit">
    <h1>עמית</h1>
    <h2 class="score">10</h2>
    <button class="minus-p">הורד נקודה</button>
    <button class="reset">איפוס</button>
    <button class="show-total">סך הכל</button>
    <h3 class="total-display">סך הכל: 0</h3>
</div>

<div class="player" id="itamar">
    <h1>איתמר</h1>
    <h2 class="score">10</h2>
    <button class="minus-p">הורד נקודה</button>
    <button class="reset">איפוס</button>
    <button class="show-total">סך הכל</button>
    <h3 class="total-display">סך הכל: 0</h3>
</div>

<div class="player" id="ariel">
    <h1>אריאל</h1>
    <h2 class="score">10</h2>
    <button class="minus-p">הורד נקודה</button>
    <button class="reset">איפוס</button>
    <button class="show-total">סך הכל</button>
    <h3 class="total-display">סך הכל: 0</h3>
</div>

<div class="player" id="yuval">
    <h1>יובל</h1>
    <h2 class="score">10</h2>
    <button class="minus-p">הורד נקודה</button>
    <button class="reset">איפוס</button>
    <button class="show-total">סך הכל</button>
    <h3 class="total-display">סך הכל: 0</h3>
</div>

<!-- אזור הכפתור הכללי -->
<div id="reset-all-container">
    <div id="reset-all-warning">⚠️ איפוס לכל השחקנים!</div>
    <button id="reset-all-btn">אפס הכל</button>
</div>

<script>
    // מערך עם כל השחקנים
    const players = [
        document.querySelector("#amit"),
        document.querySelector("#itamar"),
        document.querySelector("#ariel"),
        document.querySelector("#yuval")
    ];

    function setupPlayer(container) {
        let name = container.querySelector("h1").textContent;
        let p1 = container.querySelector(".score");
        let minusBtn = container.querySelector(".minus-p");
        let resetBtn = container.querySelector(".reset");
        let totalBtn = container.querySelector(".show-total");
        let totalDisplay = container.querySelector(".total-display");

        // טען ערכים מ-localStorage או ברירת מחדל
        let savedScore = localStorage.getItem(name + "_score");
        let savedTotal = localStorage.getItem(name + "_total");

        p1.textContent = savedScore !== null ? savedScore : 10;
        let total = savedTotal !== null ? Number(savedTotal) : 0;

        if (Number(p1.textContent) === 0) {
            minusBtn.disabled = true;
        }

        minusBtn.onclick = function () {
            let current = Number(p1.textContent) - 1;
            if(current < 0) return;
            p1.textContent = current;
            localStorage.setItem(name + "_score", current);
            if (current === 0) {
                minusBtn.disabled = true;
            }
        };

        resetBtn.onclick = function () {
            total += Number(p1.textContent);
            p1.textContent = 10;
            minusBtn.disabled = false;

            localStorage.setItem(name + "_score", 10);
            localStorage.setItem(name + "_total", total);

            if (total === 100) {
                alert("ל" + name + " יש 100 חדש!");
            }
        };

        totalBtn.onclick = function () {
            totalDisplay.textContent = "סך הכל: " + total;
        };

        // החזר את האובייקט עם פונקציית איפוס כדי שנוכל לקרוא גם מבחוץ
        return {
            resetAll: function() {
                total = 0;
                p1.textContent = 10;
                minusBtn.disabled = false;
                totalDisplay.textContent = "סך הכל: 0";
                localStorage.setItem(name + "_score", 10);
                localStorage.setItem(name + "_total", 0);
            }
        };
    }

    // צור מערך של אובייקטי שחקנים עם פונקציות איפוס
    const playerObjects = players.map(setupPlayer);

    // כפתור איפוס כללי
    document.querySelector("#reset-all-btn").onclick = function() {
        if(confirm("האם אתה בטוח שברצונך לאפס את כל השחקנים?")) {
            playerObjects.forEach(p => p.resetAll());
        }
    };
</script>

</body>
</html>