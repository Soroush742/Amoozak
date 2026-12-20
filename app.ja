const lessons = [
  { id: 'alefba', title: 'الفباورزی', desc: 'شناخت حروف فارسی', points: 10 },
  { id: 'math', title: 'ریاضی شاد', desc: 'جمع و تفریق ساده', points: 15 },
  { id: 'reading', title: 'بلندخوانی', desc: 'خواندن با صدای بلند', points: 20 },
  { id: 'colors', title: 'رنگ‌ها', desc: 'شناخت رنگ‌ها', points: 10 }
];

let state = { score: 0, done: [], lastDay: '', streak: 0 };
try {
  const s = JSON.parse(localStorage.getItem('amoozak'));
  if (s) state = s;
} catch(e) {}

function save() {
  localStorage.setItem('amoozak', JSON.stringify(state));
}

function updateStreak() {
  const today = new Date().toDateString();
  if (state.lastDay !== today) {
    const yesterday = new Date(Date.now() - 86400000).toDateString();
    state.streak = state.lastDay === yesterday ? (state.streak || 0) + 1 : 1;
    state.lastDay = today;
    save();
  }
}

function render() {
  document.getElementById('score').textContent = state.score;
  document.getElementById('streak').textContent = state.streak || 1;
  const box = document.getElementById('lessons');
  box.innerHTML = '';
  lessons.forEach(l => {
    const done = state.done.includes(l.id);
    const div = document.createElement('div');
    div.className = 'card' + (done ? ' done' : '');
    div.innerHTML = '<h3>' + l.title + '</h3><p>' + l.desc + '</p><p style="margin-top:8px;color:#6366f1;font-weight:bold">' + (done ? 'انجام شد' : '+' + l.points + ' امتیاز') + '</p>';
    div.onclick = function() { completeLesson(l); };
    box.appendChild(div);
  });
}

function completeLesson(l) {
  if (!state.done.includes(l.id)) {
    state.done.push(l.id);
    state.score += l.points;
    save();
    render();
  }
}

updateStreak();
render();
