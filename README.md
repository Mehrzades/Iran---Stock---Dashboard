# Iran---Stock---Dashboard
Finding money

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>داشبورد هوشمند بورس ایران</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b1220;color:#e5e7eb;font-family:tahoma,Arial}
header{background:#111c30;padding:22px 16px;border-bottom:1px solid #26344c}
h1{font-size:22px;margin:0 0 9px;color:#42d6c5}
.sub{font-size:12px;color:#9aa9bd}
main{max-width:1200px;margin:auto;padding:16px}
.status{padding:12px;background:#17243a;border-radius:10px;margin-bottom:16px;font-size:12px;color:#fbbf24}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px}
.card{background:#142137;border:1px solid #263751;border-radius:13px;padding:16px}
.card h3{font-size:13px;color:#9aabc2;margin:0 0 14px}
.value{font-size:22px;font-weight:bold;color:#fff}
.muted{font-size:11px;color:#8294ad;margin-top:8px}
section{margin-top:25px}
h2{font-size:16px;color:#42d6c5;margin-bottom:14px}
.panel{background:#142137;border:1px solid #263751;border-radius:13px;padding:16px}
input,select,button{font-family:inherit;border-radius:8px;padding:11px;border:1px solid #344761;background:#0c1729;color:white;font-size:12px}
input{max-width:100%;width:100%}
button{background:#087f78;border:0;cursor:pointer}
button:hover{background:#0ba397}
button.secondary{background:#344761}
button.danger{background:#923c49}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px}
.table-wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;min-width:550px;font-size:12px}
th,td{text-align:center;padding:12px 9px;border-bottom:1px solid #293951}
th{color:#9aabc2}
.empty{text-align:center;color:#8294ad;padding:24px;font-size:12px}
.green{color:#37d6a0}
.red{color:#ff727e}
.yellow{color:#f6c85f}
.formgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:9px;margin-bottom:12px}
footer{text-align:center;color:#71829a;font-size:11px;padding:30px}
small{color:#91a4bd}
</style>
</head>
<body>

<header>
<h1>📊 داشبورد هوشمند بورس ایران</h1>
<div class="sub">سامانه پایش بازار، نقدینگی و صنایع بورس و فرابورس</div>
</header>

<main>

<div class="status" id="status">
● حالت فعلی: بدون اتصال به منبع داده زنده؛ اطلاعات واقعی را با فایل داده وارد کنید.
</div>

<div class="actions">
<button onclick="document.getElementById('file').click()">بارگذاری فایل CSV</button>
<input type="file" id="file" accept=".csv,.json" hidden onchange="importData(event)">
<button class="secondary" onclick="exportWatch()">خروجی واچ‌لیست</button>
<button class="secondary" onclick="resetData()">پاک‌کردن اطلاعات واردشده</button>
</div>

<div class="grid">
<div class="card">
<h3>شاخص کل</h3>
<div class="value" id="index">—</div>
<div class="muted" id="indexChange">اطلاعات موجود نیست</div>
</div>
<div class="card">
<h3>شاخص هم‌وزن</h3>
<div class="value" id="equalIndex">—</div>
<div class="muted" id="equalChange">اطلاعات موجود نیست</div>
</div>
<div class="card">
<h3>ورود / خروج پول حقیقی</h3>
<div class="value" id="money">—</div>
<div class="muted">میلیارد تومان</div>
</div>
<div class="card">
<h3>ارزش معاملات</h3>
<div class="value" id="volume">—</div>
<div class="muted">میلیارد تومان</div>
</div>
<div class="card">
<h3>تعداد نمادهای مثبت</h3>
<div class="value green" id="positive">—</div>
<div class="muted">از داده‌های واردشده</div>
</div>
<div class="card">
<h3>تعداد نمادهای منفی</h3>
<div class="value red" id="negative">—</div>
<div class="muted">از داده‌های واردشده</div>
</div>
</div>

<section>
<h2>💰 بررسی جریان نقدینگی صنایع</h2>
<div class="panel">
<div class="muted">صنایع بر اساس ورود پول حقیقی مرتب می‌شوند.</div>
<div class="table-wrap">
<table>
<thead><tr>
<th>صنعت</th><th>ورود / خروج پول</th><th>درصد تغییر</th><th>وضعیت</th>
</tr></thead>
<tbody id="industries">
<tr><td colspan="4" class="empty">هنوز داده‌ای وارد نشده است.</td></tr>
</tbody>
</table>
</div>
</div>
</section>

<section>
<h2>🔎 شناسایی نمادها</h2>
<div class="panel">
<div class="formgrid">
<input id="search" placeholder="جست‌وجوی نماد یا صنعت..." oninput="renderStocks()">
<select id="filter" onchange="renderStocks()">
<option value="all">همه نمادها</option>
<option value="positive">نمادهای مثبت</option>
<option value="negative">نمادهای منفی</option>
<option value="inflow">ورود پول حقیقی</option>
</select>
</div>
<div class="table-wrap">
<table>
<thead><tr>
<th>نماد</th><th>صنعت</th><th>قیمت</th><th>درصد تغییر</th><th>پول حقیقی</th><th>قدرت خرید</th>
</tr></thead>
<tbody id="stocks">
<tr><td colspan="6" class="empty">اطلاعات نمادها در دسترس نیست.</td></tr>
</tbody>
</table>
</div>
</div>
</section>

<section>
<h2>⭐ واچ‌لیست نمادها</h2>
<div class="panel">
<div class="formgrid">
<input id="watchInput" placeholder="نام نماد را وارد کن">
<button onclick="addWatch()">افزودن به واچ‌لیست</button>
</div>
<div id="watchlist" class="empty">هنوز نمادی اضافه نشده است.</div>
</div>
</section>

<section>
<h2>📈 راهنمای تحلیل جریان پول</h2>
<div class="panel">
<p class="muted">برای بررسی دقیق‌تر هر صنعت، این موارد را کنار هم قرار بده:</p>
<p>۱. ورود پول حقیقی به صنعت</p>
<p>۲. ارزش معاملات نسبت به میانگین گذشته</p>
<p>۳. قدرت خریدار به فروشنده</p>
<p>۴. تعداد نمادهای مثبت در صنعت</p>
<p>۵. پایداری ورود پول در چند روز متوالی</p>
<p class="yellow">توجه: ورود پول به‌تنهایی به معنی مناسب‌بودن خرید نیست.</p>
</div>
</section>

<footer>
داشبورد هوشمند بورس ایران | نسخه ۱.۰
<br><br>
ابزار پایش و تحلیل اطلاعات؛ نه سامانه سفارش‌گذاری یا توصیه قطعی خرید و فروش.
</footer>
</main>

<script>
let data={
market:{},
industries:[],
stocks:[]
};

let watch=JSON.parse(localStorage.getItem("iranWatch")||"[]");

function number(v){
return Number(String(v??"").replace(/,/g,""))||0;
}

function fmt(v){
return number(v).toLocaleString("en-US");
}

function moneyFmt(v){
return (number(v)>0?"+":"")+fmt(v);
}

function render(){
let m=data.market||{};
document.getElementById("index").textContent=m.index?fmt(m.index):"—";
document.getElementById("equalIndex").textContent=m.equalIndex?fmt(m.equalIndex):"—";
document.getElementById("indexChange").textContent=m.indexChange!=null?m.indexChange+"٪":"اطلاعات موجود نیست";
document.getElementById("equalChange").textContent=m.equalChange!=null?m.equalChange+"٪":"اطلاعات موجود نیست";
document.getElementById("money").textContent=m.money!=null?moneyFmt(m.money):"—";
document.getElementById("volume").textContent=m.volume!=null?fmt(m.volume):"—";

let positive=data.stocks.filter(x=>number(x.change)>0).length;
let negative=data.stocks.filter(x=>number(x.change)<0).length;

document.getElementById("positive").textContent=data.stocks.length?fmt(positive):"—";
document.getElementById("negative").textContent=data.stocks.length?fmt(negative):"—";

renderIndustries();
renderStocks();
renderWatch();

if(data.stocks.length||data.industries.length||Object.keys(m).length){
document.getElementById("status").textContent="● اطلاعات واردشده نمایش داده می‌شود؛ زمان و منبع داده را بررسی کنید.";
}
}

function renderIndustries(){
let list=[...data.industries].sort((a,b)=>number(b.money)-number(a.money));
document.getElementById("industries").innerHTML=list.length?list.map(x=>`
<tr>
<td>${safe(x.name)}</td>
<td class="${number(x.money)>=0?'green':'red'}">${moneyFmt(x.money)}</td>
<td>${number(x.change)}٪</td>
<td>${number(x.money)>0?'ورود پول':'خروج پول'}</td>
</tr>`).join(""):'<tr><td colspan="4" class="empty">اطلاعات صنایع موجود نیست.</td></tr>';
}

function renderStocks(){
let q=document.getElementById("search").value.trim().toLowerCase();
let f=document.getElementById("filter").value;
let list=data.stocks.filter(x=>{
let match=(String(x.name||"")+" "+String(x.industry||"")).toLowerCase().includes(q);
let change=number(x.change);
let inflow=number(x.money)>0;
return match&&(f==="all"||(f==="positive"&&change>0)||(f==="negative"&&change<0)||(f==="inflow"&&inflow));
});
document.getElementById("stocks").innerHTML=list.length?list.map(x=>`
<tr>
<td>${safe(x.name)}</td>
<td>${safe(x.industry)}</td>
<td>${fmt(x.price)}</td>
<td class="${number(x.change)>=0?'green':'red'}">${number(x.change)}٪</td>
<td class="${number(x.money)>=0?'green':'red'}">${moneyFmt(x.money)}</td>
<td>${x.power!=null?fmt(x.power):"—"}</td>
</tr>`).join(""):'<tr><td colspan="6" class="empty">نمادی برای نمایش وجود ندارد.</td></tr>';
}

function safe(v){
return String(v??"").replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
}[c]));
}

function addWatch(){
let name=document.getElementById("watchInput").value.trim();
if(!name)return;
if(!watch.includes(name))watch.push(name);
saveWatch();
document.getElementById("watchInput").value="";
}

function saveWatch(){
localStorage.setItem("iranWatch",JSON.stringify(watch));
renderWatch();
}

function renderWatch(){
document.getElementById("watchlist").innerHTML=watch.length?
watch.map((x,i)=>`<span style="display:inline-flex;gap:8px;align-items:center;background:#24364f;padding:9px;border-radius:8px;margin:4px">
${safe(x)} <button class="danger" onclick="removeWatch(${i})">حذف</button></span>`).join("")
:"هنوز نمادی اضافه نشده است.";
}

function removeWatch(i){
watch.splice(i,1);
saveWatch();
}

function exportWatch(){
let blob=new Blob(["\uFEFF"+watch.join("\n")],{type:"text/plain;charset=utf-8"});
download(blob,"watchlist.txt");
}

function download(blob,name){
let a=document.createElement("a");
a.href=URL.createObjectURL(blob);
a.download=name;
a.click();
URL.revokeObjectURL(a.href);
}

function importData(event){
let file=event.target.files[0];
if(!file)return;
let reader=new FileReader();
reader.onload=e=>{
try{
let content=e.target.result;
let obj;
if(file.name.toLowerCase().endsWith(".json")){
obj=JSON.parse(content);
}else{
let lines=content.replace(/^\uFEFF/,"").trim().split(/\r?\n/);
let headers=lines.shift().split(",").map(x=>x.trim());
obj={};
for(let line of lines){
let cols=line.split(",");
let row={};
headers.forEach((h,i)=>row[h]=cols[i]?.trim());
if(row.type==="market")obj.market=row;
if(row.type==="industry")(obj.industries??=[]).push(row);
if(row.type==="stock")(obj.stocks??=[]).push(row);
}
}
if(!obj||typeof obj!=="object")throw Error("ساختار فایل معتبر نیست");
data={
market:obj.market||{},
industries:Array.isArray(obj.industries)?obj.industries:[],
stocks:Array.isArray(obj.stocks)?obj.stocks:[]
};
render();
alert("اطلاعات فایل با موفقیت بارگذاری شد.");
}catch(err){
alert("خطا در خواندن فایل. ساختار فایل را بررسی کن.");
}
};
reader.readAsText(file);
event.target.value="";
}

function resetData(){
if(!confirm("اطلاعات بارگذاری‌شده پاک شود؟"))return;
data={market:{},industries:[],stocks:[]};
render();
document.getElementById("status").textContent="● اطلاعات بازار پاک شد؛ هنوز به منبع زنده متصل نیست.";
}

render();
</script>
</body>
</html>
