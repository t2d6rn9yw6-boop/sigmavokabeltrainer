<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Vokabeln">
<title>Vokabeln</title>
<style>
  :root { color-scheme: light; }
  html { background: #b4ccf0; }
  h2 { text-align: center; }
  body { font: 17px system-ui, sans-serif; max-width: 480px; margin: 0 auto; padding: 16px; }
  input, select, button { font: inherit; padding: 8px; box-sizing: border-box; }
  input[type=text], select { width: 100%; margin-bottom: 8px; }
  nav { display: flex; gap: 8px; }
  #home button, #menu button { display: block; width: 100%; margin-bottom: 8px; }
  label { display: block; padding: 4px 0; }
  li { margin-bottom: 6px; }
  li button { padding: 2px 8px; margin-left: 8px; }
  body { color: #0f2a52; }
  input, select { background: #f5f9ff; color: #0f2a52; border: 1px solid #93b4e8; border-radius: 8px; }
  input[type=checkbox] { accent-color: #2563eb; }
  button { background: #1d4fbf; color: #fff; border: 1px solid #12357f; border-radius: 14px; cursor: pointer; }
  button:hover { background: #183f9c; }
  button:active { background: #12327a; }
  .flag { width: 60px; height: 40px; margin: 24px auto; border-radius: 4px;
    background: linear-gradient(90deg, #002654 33.3%, #fff 33.3% 66.6%, #ce1126 66.6%); }
</style>
</head>
<body>
<button id="back" hidden>Zurück</button>

<section id="home">
  <h2>Vokabeltrainer</h2>
  <button id="goAdd">Hinzufügen</button>
  <button id="goTrain">Üben</button>
  <div class="flag" role="img" aria-label="Französische Flagge"></div>
</section>

<section id="add" hidden>
  <h2>Ordner</h2>
  <form id="folderForm">
    <input type="text" id="folderName" placeholder="Neuer Ordner" required>
    <button>Ordner anlegen</button>
  </form>
  <ul id="folderList"></ul>

  <h2>Vokabeln</h2>
  <select id="folderSelect"></select>
  <form id="wordForm">
    <input type="text" id="q" placeholder="Wort (wird abgefragt)" required autocapitalize="off">
    <input type="text" id="a" placeholder="Übersetzung (wird eingegeben)" required autocapitalize="off">
    <button>Vokabel speichern</button>
  </form>
  <ul id="wordList"></ul>
</section>

<section id="menu" hidden>
  <h2>Trainingsmodus</h2>
  <button id="modeCards">Karteikarten</button>
  <button class="empty">Modus 2</button>
  <button class="empty">Modus 3</button>
</section>

<section id="empty" hidden>
  <p>Dieser Modus ist noch leer.</p>
</section>

<section id="train" hidden>
  <h2>Ordner auswählen</h2>
  <div id="checks"></div>
  <button id="start">Üben starten</button>

  <div id="quiz" hidden>
    <p id="status"></p>
    <h2 id="question"></h2>
    <form id="answerForm">
      <input type="text" id="answer" placeholder="Übersetzung" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false">
      <button id="check">Prüfen</button>
    </form>
    <p id="result"></p>
  </div>
</section>

<script>
const $ = id => document.getElementById(id);
const KEY = 'vokabeln';

let folders = [];
try { folders = JSON.parse(localStorage.getItem(KEY)) || []; } catch (e) {}

function save() {
  try { localStorage.setItem(KEY, JSON.stringify(folders)); }
  catch (e) { alert('Speichern nicht möglich.'); }
}

function render() {
  const selected = $('folderSelect').value;
  $('folderSelect').replaceChildren(...folders.map((f, i) => new Option(f.name, i)));
  if (folders[selected]) $('folderSelect').value = selected;
  renderWords();

  $('folderList').replaceChildren(...folders.map((f, i) => {
    const li = document.createElement('li');
    if (editing === f) {
      const name = field(f.name);
      li.append(editForm([name], () => { f.name = name.value.trim(); save(); }));
    } else if (deleting === f) {
      li.append(`"${f.name}" wirklich löschen? Bist du sicher?`,
        button('Ja', () => { folders.splice(i, 1); deleting = null; save(); render(); }),
        button('Nein', () => { deleting = null; render(); }));
    } else {
      li.append(`${f.name} (${f.words.length})`,
        button('Bearbeiten', () => { editing = f; deleting = null; render(); }),
        button('Löschen', () => { deleting = f; editing = null; render(); }));
    }
    return li;
  }));

  $('checks').replaceChildren(...folders.map((f, i) => {
    const label = document.createElement('label');
    const box = document.createElement('input');
    box.type = 'checkbox';
    box.value = i;
    label.append(box, ` ${f.name} (${f.words.length})`);
    return label;
  }));
}

let editing = null, deleting = null;

function field(value) {
  const input = document.createElement('input');
  input.type = 'text';
  input.value = value;
  input.required = true;
  input.autocapitalize = 'off';
  return input;
}

function editForm(inputs, apply) {
  const form = document.createElement('form');
  const ok = document.createElement('button');
  ok.textContent = 'Speichern';
  form.append(...inputs, ok);
  form.onsubmit = e => {
    e.preventDefault();
    if (inputs.some(input => !input.value.trim())) return;
    apply();
    editing = null;
    render();
  };
  return form;
}

function button(text, action) {
  const b = document.createElement('button');
  b.type = 'button';
  b.textContent = text;
  b.onclick = action;
  return b;
}

function renderWords() {
  const folder = folders[$('folderSelect').value];
  $('wordList').replaceChildren(...(folder ? folder.words : []).map((w, i) => {
    const li = document.createElement('li');
    if (editing === w) {
      const q = field(w.q), a = field(w.a);
      li.append(editForm([q, a], () => { w.q = q.value.trim(); w.a = a.value.trim(); save(); }));
    } else if (deleting === w) {
      li.append(`"${w.q}" wirklich löschen? Bist du sicher?`,
        button('Ja', () => { folder.words.splice(i, 1); deleting = null; save(); render(); }),
        button('Nein', () => { deleting = null; render(); }));
    } else {
      li.append(`${w.q} = ${w.a}`,
        button('Bearbeiten', () => { editing = w; deleting = null; render(); }),
        button('Löschen', () => { deleting = w; editing = null; render(); }));
    }
    return li;
  }));
}

function show(page) {
  for (const id of ['home', 'add', 'menu', 'empty', 'train']) $(id).hidden = id !== page;
  $('back').hidden = page === 'home';
  $('quiz').hidden = true;
  editing = deleting = null;
  render();
}
$('goAdd').onclick = () => show('add');
$('goTrain').onclick = () => show('menu');
$('modeCards').onclick = () => show('train');
document.querySelectorAll('.empty').forEach(b => b.onclick = () => show('empty'));
$('back').onclick = () => show($('train').hidden && $('empty').hidden ? 'home' : 'menu');
$('folderSelect').onchange = renderWords;

$('folderForm').onsubmit = e => {
  e.preventDefault();
  const name = $('folderName').value.trim();
  if (!name) return;
  folders.push({ name, words: [] });
  save();
  render();
  $('folderSelect').value = folders.length - 1;
  renderWords();
  e.target.reset();
};

$('wordForm').onsubmit = e => {
  e.preventDefault();
  const folder = folders[$('folderSelect').value];
  const q = $('q').value.trim();
  const a = $('a').value.trim();
  if (!folder) return alert('Lege zuerst einen Ordner an.');
  if (!q || !a) return;
  folder.words.push({ q, a });
  save();
  render();
  e.target.reset();
  $('q').focus();
};

// Üben
let pool = [], queue = [], current, answered, round;

function showStatus() {
  // Eine noch unbeantwortete Vokabel zählt zu den fehlenden
  const missing = queue.length + (answered ? 0 : 1);
  $('status').textContent = `Durchgang ${round} · Richtig: ${pool.length - missing} · Fehlen noch: ${missing}`;
}

function next() {
  // Sind alle richtig beantwortet, geht es wieder von vorne los
  if (!queue.length) {
    queue = [...pool].sort(() => Math.random() - 0.5);
    round++;
  }
  current = queue.pop();
  answered = false;
  $('question').textContent = current.q;
  $('answer').value = '';
  $('answer').readOnly = false;
  $('result').textContent = '';
  $('check').textContent = 'Prüfen';
  showStatus();
  $('answer').focus();
}

$('start').onclick = () => {
  pool = [...document.querySelectorAll('#checks input:checked')]
    .flatMap(box => folders[box.value].words);
  if (!pool.length) return alert('Wähle mindestens einen Ordner mit Vokabeln aus.');
  queue = [];
  round = 0;
  $('quiz').hidden = false;
  next();
};

const clean = s => s.normalize('NFC').trim().toLowerCase().replace(/\s+/g, ' ');

$('answerForm').onsubmit = e => {
  e.preventDefault();
  if (answered) return next();
  if (!$('answer').value.trim()) return;
  answered = true;
  $('answer').readOnly = true;
  const correct = clean($('answer').value) === clean(current.a);
  // Falsche Vokabeln bleiben im Durchgang und kommen später wieder
  if (!correct) queue.unshift(current);
  $('result').textContent = correct
    ? '✅ Richtig'
    : `❌ Falsch. Richtig ist: ${current.a}`;
  $('check').textContent = 'Weiter';
  showStatus();
};

render();
</script>
</body>
</html>
