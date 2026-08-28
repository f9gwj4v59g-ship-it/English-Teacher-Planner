# English-Teacher-Planner
A planning tool for English language teachers to organize lessons and materials
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>English Teacher Planner</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:#f4f6fb;color:#172033}
header{background:#18233a;color:white;padding:22px 24px;position:sticky;top:0;z-index:5}
header h1{margin:0 0 6px;font-size:25px}header p{margin:0;opacity:.8}
nav{display:flex;gap:8px;overflow:auto;padding:12px 16px;background:white;border-bottom:1px solid #ddd;position:sticky;top:86px;z-index:4}
nav button{border:0;background:#eef1f7;padding:10px 14px;border-radius:10px;white-space:nowrap;cursor:pointer}
nav button.active{background:#18233a;color:white}.container{max-width:1100px;margin:auto;padding:20px}
section{display:none}section.active{display:block}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:14px}
.card{background:white;border-radius:16px;padding:18px;box-shadow:0 3px 14px #17203312;margin-bottom:14px}
.card h3,.card h4{margin-top:0}.badge{display:inline-block;padding:5px 9px;border-radius:20px;background:#eef1f7;margin:3px;font-size:13px}
.stat{font-size:30px;font-weight:bold;margin:8px 0}.muted{color:#68738a}
table{width:100%;border-collapse:collapse;background:white;border-radius:14px;overflow:hidden;margin-top:10px}
th,td{padding:11px;border-bottom:1px solid #e7eaf0;text-align:left}th{background:#f0f3f8}
select,input,textarea{width:100%;padding:10px;border:1px solid #d5dae5;border-radius:9px;margin:6px 0 12px;font:inherit}
textarea{min-height:90px;resize:vertical}.btn{border:0;background:#18233a;color:white;padding:10px 14px;border-radius:9px;cursor:pointer}.btn.alt{background:#e8edf6;color:#172033}
.lesson{border-left:4px solid #18233a;padding-left:12px;margin:12px 0}
.game{cursor:pointer;transition:transform 0.2s}.game:hover{transform:translateY(-2px)}
ul{margin:6px 0;padding-left:20px}
@media(max-width:600px){header{padding:17px}.container{padding:14px}nav{top:76px}.stat{font-size:25px}}
</style>
</head>
<body>
<header><h1>📚 English Teacher Planner</h1><p>Beginner → Elementary → Pre-Intermediate → Intermediate</p></header>
<nav id="nav">
<button class="active" data-tab="home">🏠 Dashboard</button>
<button data-tab="roadmap">📚 Roadmap</button>
<button data-tab="week">📅 Week Plan</button>
<button data-tab="lesson">📝 Lesson Plan</button>
<button data-tab="fun">🎮 Fun Day</button>
<button data-tab="students">👨‍🎓 Students</button>
</nav>

<main class="container">
<section id="home" class="active">
<div class="grid">
<div class="card"><div class="muted">Levels</div><div class="stat">4</div>Beginner → Intermediate</div>
<div class="card"><div class="muted">Fun activities</div><div class="stat">15</div>Games & challenges</div>
<div class="card"><div class="muted">Weekly structure</div><div class="stat">5–6</div>lesson days</div>
</div>
<div class="card"><h2>👋 Teacher Dashboard</h2><p>Bugungi darsni rejalashtiring, o‘quvchilarni belgilang va haftalik Fun English Day o'tkazing.</p>
<div class="lesson"><b>💡 Tavsiya:</b> Har darsda kamida 10–15 daqiqa speaking/practice uchun qoldiring.</div></div>
</section>

<section id="roadmap">
<h2>📚 Full English Roadmap</h2>

<!-- BEGINNER -->
<div class="card">
<h3>🟢 1. Beginner (A1)</h3>
<p><b>Ketma-ketlik:</b></p>
<ul>
  <li><b>1–2-hafta (Boshlanish):</b> Alphabet & pronunciation, Greetings, Personal info, Subject pronouns (I, you, he...), To be (am/is/are), Possessive adjectives, Numbers, days, months, Family & Classroom vocabulary</li>
  <li><b>3–5-hafta (Asosiy zamon):</b> Present Simple (work/works, Do/Does, Don't/Doesn't, Adverbs of frequency), Present Continuous (am/is/are working)</li>
  <li><b>6–8-hafta (Kundalik mavzular):</b> House, Food, Jobs, Hobbies, Routine, Clothes, Weather, Places, Shopping. <i>Grammar:</i> There is/are, Have/Has got, This/That/These/Those, Some/Any, Much/Many, Can/Can't, Imperatives</li>
  <li><b>9–11-hafta (O‘tgan zamon):</b> Past Simple (worked, went, didn't, Did?), Regular/irregular verbs, Was/Were, Time expressions (yesterday, ago...)</li>
  <li><b>12–13-hafta (Kelajak):</b> Be going to, Will (plans, predictions, promises)</li>
  <li><b>Beginner oxiri:</b> Comparative & Superlative, Prepositions (in, on, at, under...), Object pronouns, Conjunctions (and, but, because, so), Modals (should, must), Basic question structures, short texts, emails, speaking.</li>
</ul>

<h4>🧠 Beginner oxirida bilishi kerak bo‘lgan asosiy zamonlar</h4>
<table>
  <tr><th>Zamon</th><th>Misol</th></tr>
  <tr><td>Present Simple</td><td>I study English.</td></tr>
  <tr><td>Present Continuous</td><td>I am studying English.</td></tr>
  <tr><td>Past Simple</td><td>I studied English.</td></tr>
  <tr><td>Future (going to)</td><td>I am going to study.</td></tr>
  <tr><td>Future (will)</td><td>I will study.</td></tr>
</table>
<p class="muted"><i>Muhim: Beginner darajada barcha zamonlarni mukammal o‘rganish shart emas. Eng asosiy maqsad — Present Simple + Present Continuous + Past Simple + basic Future ni tushunish va kundalik gaplarda ishlata olish.</i></p>
</div>

<!-- ELEMENTARY -->
<div class="card">
<h3>🔵 2. Elementary (A1–A2)</h3>
<h4>📘 Asosiy grammatikalar:</h4>
<ul>
  <li>1. Present Simple (I work every day.)</li>
  <li>2. Present Continuous (I am studying now.)</li>
  <li>3. Past Simple (I visited my friend yesterday.)</li>
  <li>4. Past Continuous (I was watching TV when he called.)</li>
  <li>5. Future — going to (I’m going to study tomorrow.)</li>
  <li>6. Future — will (I think it will rain.)</li>
  <li>7. Present Perfect — boshlang‘ich (I have visited Tashkent.)</li>
  <li>8. Comparatives & Superlatives (bigger, the best)</li>
  <li>9. Modal verbs (can, should, must, have to)</li>
  <li>10. Articles (a / an / the)</li>
  <li>11. Quantifiers (some, any, much, many, a lot of, few, little)</li>
  <li>12. Prepositions (in/on/at, under, behind, between, next to)</li>
  <li>13. Questions (What, Where, When, Why, How, How often, How much/many?)</li>
</ul>

<h4>🗣️ Vocabulary mavzulari (1000–1500 soʻz):</h4>
<span class="badge">Family</span><span class="badge">House</span><span class="badge">Food & drinks</span><span class="badge">Shopping</span><span class="badge">School</span><span class="badge">Jobs</span><span class="badge">Sports</span><span class="badge">Movies</span><span class="badge">Transport</span><span class="badge">Countries</span><span class="badge">Weather</span><span class="badge">Health</span><span class="badge">Travel</span><span class="badge">Technology</span><span class="badge">Daily routine</span><span class="badge">Clothes</span><span class="badge">City & places</span>

<h4 style="margin-top:12px">🎯 Elementary oxirida o‘quvchi:</h4>
<ul>
  <li>Kundalik hayoti haqida 5–10 daqiqa gapira olishi</li>
  <li>O‘tgan voqeani oddiy tarzda aytib bera olishi</li>
  <li>Kelajakdagi rejalarini tushuntira olishi</li>
  <li>Oddiy suhbatni tushunishi, qisqa matnlarni o‘qishi va email yozishi</li>
  <li>A2 darajadagi grammatikani yaxshi ishlata olishi kerak.</li>
</ul>
</div>

<!-- PRE-INTERMEDIATE -->
<div class="card">
<h3>🟠 3. Pre-Intermediate (A2–B1)</h3>

<h4>🔥 1. Asosiy zamonlar</h4>
<ul>
  <li><b>Present Simple / Continuous:</b> I usually work from home. / I'm working now.</li>
  <li><b>Past Simple / Continuous:</b> I went there yesterday. / I was studying when he called.</li>
  <li><b>Present Perfect ⭐:</b> I have visited Samarkand. / Have you ever been to Germany?</li>
  <li><b>Present Perfect vs Past Simple:</b> I have seen this movie. vs I saw it last week.</li>
  <li><b>Past Perfect (boshlang'ich):</b> When I arrived, he had already left.</li>
  <li><b>Future:</b> will, be going to, Present Continuous for future</li>
</ul>

<h4>🔥 2. Murakkabroq grammatika</h4>
<p>First Conditional, Second Conditional (boshlanishi), Passive Voice (basic), Reported Speech (basic), Relative Clauses, Gerund & Infinitive, Modals (should, must, have to, might, could, may), Question forms.</p>

<h4>🗣️ 3. Speaking mavzulari & ✍️ 4. Writing</h4>
<p><b>Speaking:</b> Personal info, Family, Education, Career, Travel, Tech, Sports, Movies, Money, Environment, Books, Goals, Opinions.</p>
<p><i>Farq misoli:</i> Beginner: "I like football." → Pre-Int: "I’ve been interested in football since I was a child because it helps me relax..."</p>
<p><b>Writing:</b> Informal email, Personal letter, Short story, Description, Opinion paragraph, Advantages/disadvantages, Giving advice.</p>

<h4>🧠 5. Vocabulary (2000+ soʻz)</h4>
<p>Phrasal verbs, Collocations, Synonyms/Antonyms, Word formation, Common expressions.</p>

<h4 style="margin-top:12px">🎯 Pre-Intermediate oxirida:</h4>
<ul>
  <li>B1 darajadagi oddiy suhbatlarni olib bora olishi</li>
  <li>O‘z fikrini sabab bilan tushuntira olishi va tajribalari haqida gapirishi</li>
  <li>Oddiy video/audio materiallar mazmunini tushunishi</li>
  <li>150–200 so‘zli oddiy matn yozishi kerak.</li>
</ul>
</div>
</section>

<section id="week">
<h2>📅 Weekly Plan</h2>
<div class="grid">
<div class="card"><h3>Monday</h3><b>Grammar + Vocabulary</b><p class="muted">Yangi grammar rule + 10–15 vocabulary.</p></div>
<div class="card"><h3>Tuesday</h3><b>Grammar + Speaking</b><p class="muted">Controlled practice → pair speaking.</p></div>
<div class="card"><h3>Wednesday</h3><b>Reading + Vocabulary</b><p class="muted">Short text + comprehension + new words.</p></div>
<div class="card"><h3>Thursday</h3><b>Listening + Speaking</b><p class="muted">Audio/video + questions + discussion.</p></div>
<div class="card"><h3>Friday / Saturday</h3><b>🎮 Fun English Day</b><p class="muted">Movie/short video + game + competition.</p></div>
</div>
</section>

<section id="lesson">
<h2>📝 Lesson Plan Generator</h2>
<div class="card">
<label>Level</label><select id="level"><option>Beginner</option><option>Elementary</option><option>Pre-Intermediate</option><option>Intermediate</option></select>
<label>Topic</label><input id="topic" placeholder="Masalan: Present Simple / Food / Travel">
<label>Lesson goal</label><textarea id="goal" placeholder="O‘quvchi dars oxirida nimani qila oladi?"></textarea>
<button class="btn" onclick="makePlan()">Generate Plan</button>
</div>
<div id="plan"></div>
</section>

<section id="fun">
<h2>🎮 Fun English Day</h2>

<div class="card">
<h3>🎬 Kino tavsiyalari (Darajalar bo‘yicha)</h3>
<ul>
  <li><b>Beginner:</b> Toy Story, Finding Nemo, The Lion King, Paddington</li>
  <li><b>Elementary:</b> Home Alone, Paddington, The Karate Kid, Matilda</li>
  <li><b>Pre-Intermediate:</b> The Pursuit of Happyness, Wonder, Harry Potter, The Intern</li>
</ul>
<p class="muted">👉 Eng yaxshisi: 20–30 daqiqalik qismini ko‘rsatish. To‘liq film har doim ham darsga mos kelmaydi.</p>
</div>

<h3>🎮 Har hafta o‘ynash mumkin bo‘lgan 15 ta o‘yin</h3>
<div class="grid">
<div class="card game"><h3>1. 🏆 Kahoot Quiz</h3><p>Hafta mavzularidan savollar.</p></div>
<div class="card game"><h3>2. 🤐 Taboo</h3><p>So‘zni taqiqlangan so‘zlarni ishlatmasdan tushuntirish.</p></div>
<div class="card game"><h3>3. 🎭 Charades</h3><p>So‘zni harakat bilan ko‘rsatish.</p></div>
<div class="card game"><h3>4. 🔗 Word Chain</h3><p>Oxirgi harfdan yangi so‘z aytish.</p></div>
<div class="card game"><h3>5. 🎨 Pictionary</h3><p>So‘zni chizib topdirish.</p></div>
<div class="card game"><h3>6. ❓ 20 Questions</h3><p>Bir narsani savollar orqali topish.</p></div>
<div class="card game"><h3>7. 🕵️ Who Am I?</h3><p>Peshonadagi personajni topish.</p></div>
<div class="card game"><h3>8. 💭 Guess the Word</h3><p>Ta’rif orqali so‘zni topish.</p></div>
<div class="card game"><h3>9. 🔥 Hot Seat</h3><p>Bitta o‘quvchi so‘zni ko‘rmaydi, boshqalar tushuntiradi.</p></div>
<div class="card game"><h3>10. 🎯 English Bingo</h3><p>Vocabulary bilan Bingo oʻynash.</p></div>
<div class="card game"><h3>11. 👥 Find Someone Who…</h3><p>Sinfdoshlardan savollar orqali ma’lumot topish.</p></div>
<div class="card game"><h3>12. 😄 Two Truths and a Lie</h3><p>2 ta rost, 1 ta yolg‘on gap.</p></div>
<div class="card game"><h3>13. 📖 Story Builder</h3><p>Har kim bittadan gap qo‘shib hikoya yaratadi.</p></div>
<div class="card game"><h3>14. ⚡ Speed Speaking</h3><p>1 daqiqada mavzu haqida gapirish.</p></div>
<div class="card game"><h3>15. 🔐 Escape Room</h3><p>Grammar + vocabulary topshiriqlarini yechib “escape” qilish.</p></div>
</div>

<div class="card">
<h3>🔥 Eng tavsiya qilinadigan juma formati</h3>
<p><b>🎬 20 min</b> — Movie Time</p>
<p><b>🧠 10 min</b> — Movie Vocabulary</p>
<p><b>🎮 20 min</b> — English Game</p>
<p><b>🗣️ 15 min</b> — Speaking Challenge</p>
<p><b>🏆 5 min</b> — Winner + small prize</p>
</div>
</section>

<section id="students">
<h2>👨‍🎓 Students</h2>
<div class="card">
<input id="studentName" placeholder="O‘quvchi ismi">
<select id="studentLevel"><option>Beginner</option><option>Elementary</option><option>Pre-Intermediate</option><option>Intermediate</option></select>
<button class="btn" onclick="addStudent()">+ Add student</button>
</div>
<table><thead><tr><th>Name</th><th>Level</th><th>Attendance</th><th>Test</th><th>Action</th></tr></thead><tbody id="studentRows"></tbody></table>
</section>
</main>

<script>
const buttons=document.querySelectorAll('nav button');
buttons.forEach(b=>b.onclick=()=>{buttons.forEach(x=>x.classList.remove('active'));b.classList.add('active');document.querySelectorAll('section').forEach(s=>s.classList.remove('active'));document.getElementById(b.dataset.tab).classList.add('active')});

function makePlan(){
 const topic=document.getElementById('topic').value||'Your Topic';
 const goal=document.getElementById('goal').value||'Students will understand and use the target language.';
 document.getElementById('plan').innerHTML=`
 <div class="card"><h3>📋 ${topic}</h3><p><b>Goal:</b> ${goal}</p>
 <div class="lesson"><b>1. Warm-up — 5 min</b><br>Quick questions connected to the topic.</div>
 <div class="lesson"><b>2. Presentation — 15 min</b><br>Explain the target grammar/vocabulary with simple examples.</div>
 <div class="lesson"><b>3. Controlled Practice — 15 min</b><br>Gap-fill, matching, sentence transformation or short quiz.</div>
 <div class="lesson"><b>4. Speaking/Production — 15 min</b><br>Pair work or role-based conversation using the target language.</div>
 <div class="lesson"><b>5. Review — 5 min</b><br>3–5 quick questions and error correction.</div>
 <div class="lesson"><b>🏠 Homework</b><br>10 vocabulary words + short exercise or 5–8 sentences.</div></div>`;
}
let students=JSON.parse(localStorage.getItem('etp_students')||'[]');
function render(){
 const body=document.getElementById('studentRows');body.innerHTML='';
 students.forEach((s,i)=>{body.innerHTML+=`<tr><td>${s.name}</td><td>${s.level}</td><td><input type="checkbox" ${s.att?'checked':''} onchange="att(${i},this.checked)"></td><td><input type="number" min="0" max="100" value="${s.test}" onchange="test(${i},this.value)"></td><td><button class="btn alt" onclick="del(${i})">Delete</button></td></tr>`})
}
function save(){localStorage.setItem('etp_students',JSON.stringify(students))}
function addStudent(){let n=document.getElementById('studentName').value.trim();if(!n)return;students.push({name:n,level:document.getElementById('studentLevel').value,att:false,test:0});document.getElementById('studentName').value='';save();render()}
function att(i,v){students[i].att=v;save()}function test(i,v){students[i].test=v;save()}function del(i){students.splice(i,1);save();render()}render();
</script>
</body>
</html>
