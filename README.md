# I-m-tired-
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>G21 Ultimate Link Scanner</title>

<style>

body{
    margin:0;
    background:#020202;
    color:#00ff66;
    font-family:Tahoma;
    overflow-x:hidden;
}

body::before{
    content:"";
    position:fixed;
    width:100%;
    height:100%;
    background:
    repeating-linear-gradient(
        90deg,
        rgba(0,255,0,0.05) 0px,
        rgba(0,255,0,0.05) 2px,
        transparent 2px,
        transparent 40px
    );
    animation:bg 8s linear infinite;
    z-index:-1;
}

@keyframes bg{
    from{transform:translateY(0);}
    to{transform:translateY(-60px);}
}

.container{
    width:90%;
    max-width:750px;
    margin:40px auto;
    background:#0b0b0b;
    border:2px solid #00ff66;
    border-radius:20px;
    padding:25px;
    box-shadow:0 0 25px #00ff66;
}

h1{
    text-align:center;
    color:red;
    text-shadow:0 0 15px red;
}

input{
    width:100%;
    padding:16px;
    border:none;
    border-radius:12px;
    outline:none;
    background:#111;
    color:#00ff66;
    border:1px solid #00ff66;
    font-size:16px;
    box-sizing:border-box;
}

button{
    width:100%;
    padding:16px;
    margin-top:15px;
    border:none;
    border-radius:12px;
    background:red;
    color:white;
    font-size:18px;
    cursor:pointer;
    transition:0.3s;
    font-weight:bold;
}

button:hover{
    background:#00ff66;
    color:black;
    box-shadow:0 0 20px #00ff66;
}

.result{
    margin-top:25px;
    display:none;
    padding:20px;
    border-radius:15px;
    line-height:2;
}

.safe{
    background:#052e16;
    border:1px solid #00ff66;
}

.medium{
    background:#3b2f00;
    border:1px solid orange;
    color:#ffcc66;
}

.danger{
    background:#3b0000;
    border:1px solid red;
    color:#ff6666;
}

.bar{
    width:100%;
    height:24px;
    background:#111;
    border-radius:30px;
    overflow:hidden;
    margin-top:15px;
    border:1px solid #333;
}

.fill{
    width:0%;
    height:100%;
    transition:1s;
}

.box{
    margin-top:20px;
    background:#111;
    padding:15px;
    border-radius:12px;
    border:1px solid #222;
}

.loading{
    display:none;
    text-align:center;
    margin-top:20px;
    color:white;
}

.footer{
    margin-top:25px;
    text-align:center;
    color:#00ff66;
}

.footer span{
    color:red;
    font-weight:bold;
}

</style>
</head>
<body>

<div class="container">

<h1>☠ G21 ULTIMATE SCANNER ☠</h1>

<input type="text" id="url" placeholder="ضع الرابط لفحصه">

<button onclick="scan()">بدء الفحص</button>

<div class="loading" id="loading">
جارِ تحليل الرابط...
</div>

<div class="result" id="result">

<div id="mainText"></div>

<div class="bar">
<div class="fill" id="fill"></div>
</div>

<div class="box" id="details"></div>

<div class="box" id="tips"></div>

</div>

<div class="footer">
Telegram :
<span>@G21_G2</span>
</div>

</div>

<script>

async function scan(){

    let url = document.getElementById("url").value.trim();

    let result = document.getElementById("result");
    let mainText = document.getElementById("mainText");
    let fill = document.getElementById("fill");
    let details = document.getElementById("details");
    let tips = document.getElementById("tips");
    let loading = document.getElementById("loading");

    if(url === ""){
        alert("ضع رابط");
        return;
    }

    loading.style.display = "block";
    result.style.display = "none";

    let risk = 0;
    let reasons = [];

    // HTTP
    if(url.startsWith("http://")){
        risk += 40;
        reasons.push("❌ يستخدم HTTP غير الآمن");
    }else{
        reasons.push("✅ يستخدم HTTPS");
    }

    // IP مباشر
    let ipRegex = /(\\d{1,3}\\.){3}\\d{1,3}/;

    if(ipRegex.test(url)){
        risk += 35;
        reasons.push("☠ يستخدم IP مباشر");
    }

    // وجود @
    if(url.includes("@")){
        risk += 35;
        reasons.push("☠ يحتوي @ داخل الرابط");
    }

    // دومينات خطيرة
    let badDomains = [
        ".tk",".xyz",".ru",".gq",".ml",".cf"
    ];

    badDomains.forEach(d=>{
        if(url.includes(d)){
            risk += 20;
            reasons.push("⚠ دومين مشبوه");
        }
    });

    // كلمات تصيد
    let phishingWords = [
        "login",
        "verify",
        "account",
        "bank",
        "paypal",
        "gift",
        "free",
        "bonus",
        "steam",
        "crypto",
        "wallet",
        "password",
        "security",
        "confirm"
    ];

    phishingWords.forEach(word=>{
        if(url.toLowerCase().includes(word)){
            risk += 10;
            reasons.push("⚠ يحتوي كلمات تصيد");
        }
    });

    // روابط مختصرة
    let shorteners = [
        "bit.ly",
        "tinyurl",
        "t.co",
        "goo.gl",
        "cutt.ly",
        "is.gd"
    ];

    shorteners.forEach(site=>{
        if(url.includes(site)){
            risk += 30;
            reasons.push("⚠ رابط مختصر");
        }
    });

    // رابط طويل
    if(url.length > 100){
        risk += 15;
        reasons.push("⚠ الرابط طويل بشكل مريب");
    }

    // كثرة الشرطات
    let dashCount = (url.match(/-/g) || []).length;

    if(dashCount >= 4){
        risk += 15;
        reasons.push("⚠ كثرة الشرطات داخل الرابط");
    }

    // كثرة الأرقام
    let numbers = (url.match(/[0-9]/g) || []).length;

    if(numbers >= 8){
        risk += 15;
        reasons.push("⚠ يحتوي أرقام كثيرة");
    }

    // تقليد مواقع مشهورة
    let fakeBrands = [
        "paypaI",
        "faceb00k",
        "g00gle",
        "micr0soft",
        "amaz0n"
    ];

    fakeBrands.forEach(site=>{
        if(url.toLowerCase().includes(site.toLowerCase())){
            risk += 50;
            reasons.push("☠ محاولة تقليد موقع مشهور");
        }
    });

    // data:
    if(url.startsWith("data:")){
        risk += 60;
        reasons.push("☠ يستخدم Data URL");
    }

    // javascript:
    if(url.startsWith("javascript:")){
        risk += 80;
        reasons.push("☠ يحتوي JavaScript خبيث");
    }

    // صلاحيات كاميرا/مايك وهمية
    if(
        url.toLowerCase().includes("camera") ||
        url.toLowerCase().includes("mic") ||
        url.toLowerCase().includes("permission")
    ){
        risk += 20;
        reasons.push("⚠ قد يطلب صلاحيات حساسة");
    }

    if(risk > 100){
        risk = 100;
    }

    setTimeout(()=>{

        loading.style.display = "none";
        result.style.display = "block";

        if(risk <= 25){

            result.className = "result safe";

            mainText.innerHTML = `
            ✅ الرابط يبدو آمن نسبياً<br>
            نسبة الخطورة : ${risk}%
            `;

            fill.style.background = "#00ff66";
        }

        else if(risk <= 60){

            result.className = "result medium";

            mainText.innerHTML = `
            ⚠ الرابط متوسط الخطورة<br>
            نسبة الخطورة : ${risk}%
            `;

            fill.style.background = "orange";
        }

        else{

            result.className = "result danger";

            mainText.innerHTML = `
            ☠ الرابط خطير أو تصيد محتمل<br>
            نسبة الخطورة : ${risk}%
            `;

            fill.style.background = "red";
        }

        fill.style.width = risk + "%";

        details.innerHTML = `
        <b>تفاصيل الفحص :</b><br><br>
        ${reasons.join("<br>")}
        `;

        tips.innerHTML = `
        <b>نصائح الحماية :</b><br><br>
        • لا تفتح الروابط المجهولة<br>
        • لا تعطي صلاحيات كاميرا أو مايك لمواقع غير موثوقة<br>
        • تحقق من الدومين جيداً<br>
        • لا تدخل كلمة السر داخل مواقع مشبوهة
        `;

    },1500);
}

</script>

</body>
</html>
