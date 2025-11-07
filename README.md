<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SafePatrol – Hazard Hunters</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root {
--light-blue: #A8D8FF;
--light-teal: #AEE6E6;
--navy: #002D5B;
--bg: #F4FAFF;
--text: #1f2937;
}
*{box-sizing:border-box;}
body{
margin:0;
font-family:'Inter',sans-serif;
background:var(--bg);
color:var(--text);
}
header{
background:linear-gradient(90deg,var(--light-blue),var(--light-teal));
padding:15px 20px;
display:flex;
justify-content:space-between;
align-items:center;
color:var(--navy);
box-shadow:0 2px 8px rgba(0,0,0,0.1);
}
header h1{margin:0;font-size:20px;font-weight:700;}
main{padding:18px 16px 90px;max-width:1000px;margin:auto;}
h2{margin-top:0;color:var(--navy);}
.card{
background:#fff;
border-radius:12px;
box-shadow:0 4px 14px rgba(0,0,0,0.05);
padding:16px;
margin-bottom:18px;
}
.dashboard-stats{display:flex;gap:12px;flex-wrap:wrap;}
.stat{flex:1;min-width:120px;background:linear-gradient(180deg,#A8D8FF33,#AEE6E633);
border-radius:10px;text-align:center;padding:12px;}
.stat-number{font-size:22px;font-weight:700;color:var(--navy);}
.stat-label{font-size:13px;color:#555;}
.page{display:none;}
.page.active{display:block;}
button{
cursor:pointer;
border:0;
border-radius:8px;
padding:9px 14px;
font-weight:600;
font-family:'Inter',sans-serif;
}
.btn-primary{background:var(--navy);color:white;}
.btn-ghost{background:transparent;border:1px solid #ccc;color:var(--navy);}
input,textarea{
width:100%;
border:1px solid #ddd;
border-radius:8px;
padding:8px;
font-family:inherit;
font-size:14px;
}
label{font-size:14px;font-weight:600;}
#feedList .item{
border-bottom:1px solid #eee;
padding:10px 0;
}
#feedList .title{font-weight:700;color:var(--navy);}
#feedList .meta{font-size:12px;color:#555;margin-bottom:6px;}
nav{
position:fixed;left:0;right:0;bottom:0;height:64px;background:#fff;
box-shadow:0 -2px 8px rgba(0,0,0,0.1);
display:flex;justify-content:space-around;align-items:center;
}
nav button{
background:none;border:none;color:#64748b;
display:flex;flex-direction:column;align-items:center;font-size:14px;
}
nav button.active{color:var(--navy);font-weight:600;}
#mapPlaceholder{
height:420px;border-radius:12px;
background:linear-gradient(135deg,#A8D8FF33,#AEE6E633);
display:flex;align-items:center;justify-content:center;
color:#555;font-size:18px;
}
.toast{
position:fixed;right:16px;bottom:80px;background:var(--navy);
color:white;padding:10px 14px;border-radius:8px;
opacity:0;transform:translateY(10px);transition:all .3s;
}
</style>
</head>
<body>
<header>
<h1>SafePatrol</h1>
<div>Hazard Hunters</div>
</header>

<main>
<!-- Dashboard -->
<section id="home" class="page active">
<h2>Dashboard</h2>
<div class="card">
<div><b>Robot Status:</b> Active – Auto Patrol Mode</div>
<div style="margin-top:10px" class="dashboard-stats">
<div class="stat"><div class="stat-number" id="statTotal">0</div><div class="stat-label">Total Reports</div></div>
<div class="stat"><div class="stat-number" id="statOpen">0</div><div class="stat-label">Open</div></div>
<div class="stat"><div class="stat-number" id="statResolved">0</div><div class="stat-label">Resolved</div></div>
</div>
</div>

<div class="card">
<h3>Robot Patrol Panel</h3>
<p>Press “Refresh Patrol” to simulate the robot’s latest scan and automatically detect a new hazard.</p>
<button id="refreshPatrol" class="btn-primary">🔄 Refresh Patrol</button>
<p id="lastHazard" style="margin-top:10px;color:#444;font-size:14px;">No recent patrol yet.</p>
</div>

<div class="card">
<h3>Latest Alert</h3>
<p id="latestAlert">No alerts yet.</p>
</div>
</section>

<!-- Map -->
<section id="map" class="page">
<h2>Map</h2>
<div id="mapPlaceholder">🗺️ Interactive map feature coming soon</div>
</section>

<!-- Report -->
<section id="report" class="page">
<h2>Report Hazard</h2>
<div class="card">
<form id="reportForm">
<label>Title</label>
<input type="text" id="title" placeholder="E.g., Broken streetlight near park" required>
<label>Description</label>
<textarea id="desc" rows="3" placeholder="Add brief details..."></textarea>
<label>Location</label>
<input type="text" id="loc" placeholder="Enter address or area">
<label>Photo (optional)</label>
<input type="file" id="photo" accept="image/*">
<div style="margin-top:12px;text-align:right;">
<button type="submit" class="btn-primary">Submit Report</button>
</div>
</form>
</div>
</section>

<!-- Feed -->
<section id="feed" class="page">
<h2>Community Feed</h2>
<div id="feedList" class="card"></div>
</section>

<!-- Profile -->
<section id="profile" class="page">
<h2>Profile</h2>
<div class="card">
<p><b>User:</b> Guest</p>
<p><b>Reports made:</b> <span id="myCount">0</span></p>
<p><b>About:</b> SafePatrol combines smart robotics and citizen participation to build safer, smarter communities.</p>
</div>
</section>
</main>

<nav>
<button data-target="home" class="active">🏠<span>Home</span></button>
<button data-target="map">🗺️<span>Map</span></button>
<button data-target="report">✏️<span>Report</span></button>
<button data-target="feed">👥<span>Feed</span></button>
<button data-target="profile">👤<span>Profile</span></button>
</nav>

<div id="toast" class="toast"></div>

<script>
// --- Page switching ---
const pages=document.querySelectorAll('.page');
const tabs=document.querySelectorAll('nav button');
tabs.forEach(tab=>{
tab.onclick=()=>{
tabs.forEach(t=>t.classList.remove('active'));
tab.classList.add('active');
pages.forEach(p=>p.classList.remove('active'));
document.getElementById(tab.dataset.target).classList.add('active');
};
});

// --- Local data ---
let reports=JSON.parse(localStorage.getItem('safeReports')||'[]');
function saveReports(){localStorage.setItem('safeReports',JSON.stringify(reports));}

// --- Stats + Feed update ---
function updateStats(){
document.getElementById('statTotal').textContent=reports.length;
document.getElementById('statOpen').textContent=reports.filter(r=>r.status==="open").length;
document.getElementById('statResolved').textContent=reports.filter(r=>r.status==="resolved").length;
document.getElementById('myCount').textContent=reports.length;
const latest=reports[reports.length-1];
document.getElementById('latestAlert').textContent=latest ? `${latest.title} — ${latest.location}` : 'No alerts yet.';
}
function renderFeed(){
const feed=document.getElementById('feedList');
feed.innerHTML='';
if(reports.length===0){feed.innerHTML='<p>No reports yet.</p>';return;}
reports.slice().reverse().forEach(r=>{
const div=document.createElement('div');
div.className='item';
div.innerHTML=`
<div class="title">${r.title}</div>
<div class="meta">${r.location||'Unknown location'} • ${r.status} • ${new Date(r.time).toLocaleString()}</div>
<div>${r.desc||''}</div>
${r.photo?`<img src="${r.photo}" style="width:100%;max-width:300px;border-radius:8px;margin-top:6px;">`:''}
<div style="margin-top:6px;"><button class="btn-ghost" onclick="resolveReport('${r.id}')">Mark Resolved</button></div>
`;
feed.appendChild(div);
});
}
function resolveReport(id){
const r=reports.find(x=>x.id===id);
if(!r)return;
r.status="resolved";
saveReports();
toast("Marked as resolved");
updateStats();
renderFeed();
}

// --- Toast helper ---
function toast(msg){
const t=document.getElementById('toast');
t.textContent=msg;
t.style.opacity=1;
t.style.transform="translateY(0)";
setTimeout(()=>{t.style.opacity=0;t.style.transform="translateY(10px)";},3000);
}

// --- Manual Report form ---
document.getElementById('reportForm').onsubmit=e=>{
e.preventDefault();
const title=document.getElementById('title').value.trim();
const desc=document.getElementById('desc').value.trim();
const location=document.getElementById('loc').value.trim();
if(!title){toast("Please enter a title.");return;}
const file=document.getElementById('photo').files[0];
const report={id:Date.now().toString(),title,desc,location,status:"open",time:Date.now()};
if(file){
const reader=new FileReader();
reader.onload=()=>{
report.photo=reader.result;
addReport(report);
};
reader.readAsDataURL(file);
} else addReport(report);
function addReport(r){
reports.push(r);saveReports();updateStats();renderFeed();
e.target.reset();toast("Hazard reported successfully!");
}
};

// --- Robot Patrol Simulator ---
const hazards=[
{title:"Loose Electric Cable",desc:"Detected near main street junction",location:"Sector 5 – East Zone"},
{title:"Fallen Tree",desc:"Blocking small pathway",location:"Parkside Road"},
{title:"Water Leakage",desc:"Detected on road surface",location:"Green Avenue"},
{title:"Pothole Detected",desc:"Depth 6 inches, near curb",location:"Sunset Blvd"},
{title:"Debris on Road",desc:"Metal pieces scattered",location:"Industrial Area 2"},
{title:"Streetlight Fault",desc:"Low brightness detected",location:"Al Noor Street"}
];
document.getElementById('refreshPatrol').onclick=()=>{
const hazard=hazards[Math.floor(Math.random()*hazards.length)];
const report={id:Date.now().toString(),...hazard,status:"open",time:Date.now()};
reports.push(report);saveReports();updateStats();renderFeed();
document.getElementById('lastHazard').textContent=`Robot detected: ${hazard.title} at ${hazard.location}`;
toast("🤖 New hazard detected by robot!");
};

// --- Initialize on load ---
updateStats();
renderFeed();
</script>
</body>
</html>
