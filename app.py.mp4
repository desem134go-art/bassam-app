import os, sqlite3, subprocess
from flask import Flask, render_template_string, request, redirect, url_for, session, send_from_directory, jsonify
from werkzeug.utils import secure_filename

app = Flask(__name__)
app.secret_key = 'bassam_hamza_pro_2026'
V_DIR, A_DIR, W_DIR = 'static/videos', 'static/avatars', 'static/watermarked'
for d in [V_DIR, A_DIR, W_DIR]: os.makedirs(d, exist_ok=True)
DB = 'community_v2.db'

def db():
    c = sqlite3.connect(DB)
    c.execute('CREATE TABLE IF NOT EXISTS users (phone TEXT PRIMARY KEY, name TEXT, avatar TEXT DEFAULT "")')
    c.execute('CREATE TABLE IF NOT EXISTS videos (id INTEGER PRIMARY KEY AUTOINCREMENT, filename TEXT, uploader TEXT, likes INT DEFAULT 0, repost_of TEXT DEFAULT "")')
    c.execute('CREATE TABLE IF NOT EXISTS comments (id INTEGER PRIMARY KEY AUTOINCREMENT, vid_id INT, uname TEXT, text TEXT)')
    c.execute('CREATE TABLE IF NOT EXISTS follows (follower TEXT, followed TEXT, PRIMARY KEY(follower, followed))')
    c.execute('CREATE TABLE IF NOT EXISTS favs (phone TEXT, vid_id INT, PRIMARY KEY(phone, vid_id))')
    c.execute('CREATE TABLE IF NOT EXISTS msgs (id INTEGER PRIMARY KEY AUTOINCREMENT, s TEXT, r TEXT, txt TEXT)')
    c.execute('CREATE TABLE IF NOT EXISTS lives (phone TEXT PRIMARY KEY, name TEXT, title TEXT)')
    c.execute('CREATE TABLE IF NOT EXISTS live_msgs (id INTEGER PRIMARY KEY AUTOINCREMENT, live_phone TEXT, uname TEXT, txt TEXT)')
    c.commit()
    return c

db().close()

@app.route('/manifest.json')
def manifest():
    return jsonify({"name":"مجتمع بسام حمزة","short_name":"بسام حمزة","start_url":"/","display":"standalone","background_color":"#000","theme_color":"#000","icons":[{"src":"/static/icon.svg","sizes":"192x192","type":"image/svg+xml"}]})

LOGIN = '''<!DOCTYPE html><html dir="rtl"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>بسام حمزة يرحب بكم</title><style>body{background:linear-gradient(135deg,#0f172a,#1e1b4b);color:#fff;font-family:Tahoma;display:flex;justify-content:center;align-items:center;height:100vh;margin:0;padding:20px}.box{background:#1e293b;padding:28px;border-radius:20px;width:100%;max-width:370px;text-align:center;box-shadow:0 10px 30px rgba(0,0,0,.6)}h2{color:#38bdf8;font-size:21px;margin-bottom:18px;line-height:1.5}input{width:100%;padding:13px;margin-bottom:12px;border-radius:10px;border:1px solid #334155;background:#0f172a;color:#fff;text-align:center;box-sizing:border-box;font-size:15px}.btn{width:100%;padding:13px;border:none;border-radius:10px;font-size:16px;font-weight:bold;cursor:pointer;margin-bottom:10px}.p-btn{background:linear-gradient(45deg,#00f2fe,#ff0050);color:#fff}.g-btn{background:#fff;color:#1e293b;display:flex;align-items:center;justify-content:center;gap:8px}</style></head><body><div class="box"><h2>✨ بسام حمزة يرحب بكم في مجتمعنا ✨</h2><form method="POST"><input name="name" placeholder="اكتب اسمك الكامل" required><input type="tel" name="phone" placeholder="رقم التلفون" required><button class="btn p-btn">دخول برقم التلفون 📱</button></form><div style="margin:10px 0;color:#94a3b8">أو</div><form method="POST" action="/google_login"><input name="g_email" placeholder="بريد جوجل (example@gmail.com)" required><button class="btn g-btn"><span>🇬</span> الدخول بحساب جوجل</button></form></div></body></html>'''
FEED = '''<!DOCTYPE html><html dir="rtl"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"><link rel="manifest" href="/manifest.json"><title>مجتمع بسام حمزة</title><style>*{box-sizing:border-box;margin:0;padding:0}body{background:#000;color:#fff;font-family:Tahoma;overflow:hidden}.top{position:fixed;top:10px;right:10px;left:10px;z-index:20;display:flex;justify-content:space-between;align-items:center;background:rgba(0,0,0,.55);padding:6px 12px;border-radius:14px}.tabs{display:flex;gap:12px}.tabs a{color:#94a3b8;text-decoration:none;font-weight:bold;font-size:14px}.tabs a.act{color:#fff;border-bottom:2px solid #ff0050;padding-bottom:2px}.live-badge{background:#ef4444;color:#fff;padding:4px 10px;border-radius:8px;text-decoration:none;font-size:12px;font-weight:bold}.feed{height:100vh;overflow-y:scroll;scroll-snap-type:y mandatory}.card{position:relative;height:100vh;scroll-snap-align:start;display:flex;justify-content:center;align-items:center}video{width:100%;height:100%;object-fit:cover}.ov{position:absolute;bottom:72px;right:12px;left:75px;z-index:10;text-shadow:1px 1px 4px #000}.av{width:32px;height:32px;border-radius:50%;object-fit:cover;border:2px solid #38bdf8}.f-btn{background:#ff0050;color:#fff;border:none;padding:2px 8px;border-radius:6px;font-size:11px;margin-right:6px;text-decoration:none}.acts{position:absolute;bottom:75px;left:10px;display:flex;flex-direction:column;gap:11px;z-index:10;align-items:center}.btn{background:rgba(255,255,255,.2);border:none;color:#fff;width:42px;height:42px;border-radius:50%;font-size:18px;display:flex;justify-content:center;align-items:center;text-decoration:none}.nav{position:fixed;bottom:0;width:100%;height:58px;background:#0f172a;display:flex;justify-content:space-around;align-items:center;z-index:20}.nav a{color:#cbd5e1;text-decoration:none;font-size:12px;font-weight:bold}.up{background:linear-gradient(45deg,#00f2fe,#ff0050);color:#fff;border:none;padding:7px 14px;border-radius:10px;font-weight:bold}.cbox{max-height:65px;overflow-y:auto;font-size:11px;background:rgba(0,0,0,.55);padding:5px;border-radius:8px;margin-top:4px}</style></head><body>
<div class="top"><a href="/lives" class="live-badge">🔴 بث مباشر</a><div class="tabs"><a href="/?tab=for_you" class="{{'act' if tab=='for_you' else ''}}">مقترحات</a><a href="/?tab=friends" class="{{'act' if tab=='friends' else ''}}">أصدقائي</a></div><span style="font-size:11px;color:#38bdf8">بسام حمزة</span></div>
<div class="feed">{% for v in vids %}<div class="card"><video preload="none" src="/static/videos/{{v.f}}" loop playsinline onclick="this.paused?this.play():this.pause()"></video><div class="ov">{% if v.rep %}<div style="font-size:11px;color:#34d399">🔁 أعاد النشر: {{v.rep}}</div>{% endif %}<div style="display:flex;align-items:center;margin-bottom:4px"><img src="{{'/static/avatars/'+v.av if v.av else 'data:image/svg+xml;utf8,<svg xmlns=%22http://w3.org viewBox=%220 0 100 100%22><circle cx=%2250%22 cy=%2250%22 r=%2250%22 fill=%22%23ff0050%22/></svg>'}}" class="av"><b style="color:#38bdf8;margin-right:6px">@{{v.un}}</b>{% if v.up != me[0] %}<a href="/follow/{{v.up}}" class="f-btn">{{'متابَع' if v.is_f else '+ متابعة'}}</a>{% endif %}</div><div style="font-size:13px">{{v.f}}</div>{% if v.cs %}<div class="cbox">{% for c in v.cs %}<div><b>{{c[0]}}:</b> {{c[1]}}</div>{% endfor %}</div>{% endif %}</div><div class="acts"><div style="text-align:center"><button class="btn" onclick="lk({{v.id}},this)">❤️</button><small id="l-{{v.id}}">{{v.l}}</small></div><div style="text-align:center"><button class="btn" onclick="cm({{v.id}})">💬</button><small>{{v.cs|length}}</small></div><div style="text-align:center"><a href="/repost/{{v.id}}" class="btn">🔁</a><small>نشر</small></div><div style="text-align:center"><a href="/fav/{{v.id}}" class="btn" style="{{'background:#eab308' if v.is_fav else ''}}">🔖</a><small>مفضلة</small></div><div style="text-align:center"><a href="/dl/{{v.f}}" class="btn">⬇️</a><small>تنزيل</small></div></div></div>{% else %}<div style="text-align:center;margin-top:40vh"><h3>لا توجد مقاطع هنا بعد 🎥</h3></div>{% endfor %}</div>
<div class="nav"><a href="/" style="color:#38bdf8">🏠 الرئيسية</a><a href="/users">✉️ الرسائل</a><form id="uf" action="/up" method="POST" enctype="multipart/form-data"><input type="file" id="fi" name="v" accept="video/*" hidden onchange="document.getElementById('uf').submit()"><button type="button" class="up" onclick="document.getElementById('fi').click()">+ نشر</button></form><a href="/lives">🔴 بث</a><a href="/me">👤 حسابي</a></div>
<script>function lk(id,b){fetch('/lk/'+id,{method:'POST'}).then(r=>r.json()).then(d=>{document.getElementById('l-'+id).innerText=d.l;b.style.background='#ff0050'})}function cm(id){let t=prompt('اكتب تعليقك:');if(t)fetch('/cm/'+id,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({t:t})}).then(()=>location.reload())}const o=new IntersectionObserver(es=>es.forEach(e=>{let v=e.target.querySelector('video');if(v)e.isIntersecting?v.play().catch(()=>{}):(v.pause(),v.currentTime=0)}),{threshold:.7});document.querySelectorAll('.card').forEach(c=>o.observe(c));</script></body></html>'''
LIVE_LIST = '''<!DOCTYPE html><html dir="rtl"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>البث المباشر</title><style>body{background:#0f172a;color:#fff;font-family:Tahoma;padding:15px}.card{background:#1e293b;padding:15px;border-radius:14px;margin-top:12px;display:flex;justify-content:space-between;align-items:center}.btn{background:#ef4444;color:#fff;padding:10px 16px;border-radius:10px;text-decoration:none;font-weight:bold;border:none}</style></head><body><div style="display:flex;justify-content:space-between;align-items:center"><h3>🔴 البثوث المباشرة الآن</h3><a href="/" style="color:#38bdf8;text-decoration:none">رجوع ↩️</a></div><form action="/start_live" method="POST" style="margin-top:15px;display:flex;gap:8px"><input name="title" placeholder="عنوان بثك المباشر..." required style="flex:1;padding:10px;border-radius:10px;border:none;background:#1e293b;color:#fff"><button class="btn">ابدأ بث مباشر 🎥</button></form>{% for l in lives %}<div class="card"><div><b>🔴 {{l[1]}}</b><br><small style="color:#94a3b8">{{l[2]}}</small></div><a href="/watch_live/{{l[0]}}" class="btn" style="background:#10b981">مشاهدة 👁️</a></div>{% else %}<p style="text-align:center;color:#94a3b8;margin-top:40px">لا يوجد بث مباشر حالياً، كن أول من يبث!</p>{% endfor %}</body></html>'''

LIVE_ROOM = '''<!DOCTYPE html><html dir="rtl"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>بث مباشر</title><style>body{background:#000;color:#fff;font-family:Tahoma;margin:0;display:flex;flex-direction:column;height:100vh}.top{padding:12px;background:rgba(239,68,68,.85);display:flex;justify-content:space-between;align-items:center}.cam{flex:1;background:#111;display:flex;justify-content:center;align-items:center;position:relative}video{width:100%;height:100%;object-fit:cover}.chat{height:180px;background:rgba(15,23,42,.9);padding:10px;overflow-y:auto;font-size:13px}.bar{display:flex;padding:8px;background:#1e293b;gap:6px}input{flex:1;padding:10px;border-radius:15px;border:none;background:#0f172a;color:#fff}button{background:#ef4444;color:#fff;border:none;padding:0 15px;border-radius:15px;font-weight:bold}</style></head><body><div class="top"><b>🔴 بث: {{l[1]}} - {{l[2]}}</b><a href="{{'/end_live' if is_host else '/lives'}}" style="color:#fff;text-decoration:none;font-weight:bold">{{'إنهاء البث ✖️' if is_host else 'خروج ↩️'}}</a></div><div class="cam">{% if is_host %}<video id="v" autoplay playsinline muted></video><script>navigator.mediaDevices.getUserMedia({video:true,audio:true}).then(s=>document.getElementById('v').srcObject=s).catch(()=>alert('يرجى السماح للكاميرا'));</script>{% else %}<div style="text-align:center"><h2>🔴 {{l[1]}} يبث مباشرة الآن</h2><p style="color:#94a3b8;margin-top:8px">شارك بالتعليقات المباشرة في الأسفل</p></div>{% endif %}</div><div class="chat" id="cb">{% for m in ms %}<div><b style="color:#38bdf8">{{m[0]}}:</b> {{m[1]}}</div>{% endfor %}</div><form class="bar" method="POST"><input name="t" placeholder="علّق على البث المباشر..." required><button>إرسال</button></form></body></html>'''

ME_HTML = '''<!DOCTYPE html><html dir="rtl"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>حسابي</title><style>body{background:#0f172a;color:#fff;font-family:Tahoma;text-align:center;padding:15px}.box{background:#1e293b;padding:20px;border-radius:16px;max-width:380px;margin:auto}img{width:90px;height:90px;border-radius:50%;object-fit:cover;border:3px solid #38bdf8}.b{display:block;width:100%;padding:11px;margin-top:8px;border-radius:10px;border:none;font-weight:bold;color:#fff;text-decoration:none}.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:15px}video{width:100%;height:140px;object-fit:cover;border-radius:8px}</style></head><body><div class="box"><img src="{{'/static/avatars/'+me[2] if me[2] else 'data:image/svg+xml;utf8,<svg xmlns=%22http://w3.org viewBox=%220 0 100 100%22><circle cx=%2250%22 cy=%2250%22 r=%2250%22 fill=%22%2338bdf8%22/></svg>'}}"><h3>{{me[1]}}</h3><small style="color:#94a3b8">{{me[0]}}</small><form action="/av" method="POST" enctype="multipart/form-data"><input type="file" id="ai" name="a" accept="image/*" hidden onchange="this.form.submit()"><button type="button" class="b" style="background:#0284c7" onclick="document.getElementById('ai').click()">📷 تغيير صورتي</button></form><a href="/" class="b" style="background:#334155">🏠 الرئيسية</a><a href="/out" class="b" style="background:#dc2626">🚪 خروج</a><h4 style="margin-top:18px;color:#eab308">🔖 مقاطعي المفضلة ({{favs|length}})</h4><div class="grid">{% for f in favs %}<video preload="none" src="/static/videos/{{f[0]}}" controls></video>{% endfor %}</div></div></body></html>'''

USERS_HTML = '''<!DOCTYPE html><html dir="rtl"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>الرسائل</title><style>body{background:#0f172a;color:#fff;font-family:Tahoma;padding:15px}.r{display:flex;justify-content:space-between;align-items:center;background:#1e293b;padding:12px;border-radius:12px;margin-top:10px}img{width:42px;height:42px;border-radius:50%;object-fit:cover}.c{background:#10b981;color:#fff;padding:7px 14px;border-radius:8px;text-decoration:none;font-weight:bold}</style></head><body><div style="display:flex;justify-content:space-between"><h3>🔒 محادثات خاصة مشفرة</h3><a href="/" style="color:#38bdf8;text-decoration:none">رجوع ↩️</a></div>{% for u in us %}<div class="r"><div style="display:flex;align-items:center;gap:10px"><img src="{{'/static/avatars/'+u[2] if u[2] else 'data:image/svg+xml;utf8,<svg xmlns=%22http://w3.org viewBox=%220 0 100 100%22><circle cx=%2250%22 cy=%2250%22 r=%2250%22 fill=%22%23ff0050%22/></svg>'}}"><div><b>{{u[1]}}</b><br><small style="color:#94a3b8">{{u[0]}}</small></div></div><a href="/chat/{{u[0]}}" class="c">مراسلة 💬</a></div>{% endfor %}</body></html>'''

CHAT_HTML = '''<!DOCTYPE html><html dir="rtl"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>محادثة</title><style>body{background:#0f172a;color:#fff;font-family:Tahoma;margin:0;display:flex;flex-direction:column;height:100vh}.t{background:#1e293b;padding:12px;display:flex;justify-content:space-between}.ms{flex:1;padding:12px;overflow-y:auto;display:flex;flex-direction:column;gap:8px}.m{max-width:75%;padding:10px;border-radius:12px}.s{background:#0284c7;align-self:flex-start}.r{background:#334155;align-self:flex-end}form{display:flex;padding:10px;background:#1e293b;gap:8px}input{flex:1;padding:10px;border-radius:18px;border:none;background:#0f172a;color:#fff}button{background:#10b981;color:#fff;border:none;padding:0 18px;border-radius:18px;font-weight:bold}</style></head><body><div class="t"><b>🔒 محادثة خاصة مع {{o[1]}}</b><a href="/users" style="color:#38bdf8;text-decoration:none">رجوع ↩️</a></div><div class="ms">{% for m in ms %}<div class="m {{'s' if m[0]==me else 'r'}}">{{m[1]}}</div>{% endfor %}</div><form method="POST"><input name="t" placeholder="رسالة خاصة لا يراها غيركما..." required><button>إرسال</button></form></body></html>'''
@app.route('/', methods=['GET', 'POST'])
def index():
    c = db()
    if 'p' not in session:
        if request.method == 'POST':
            n, p = request.form['name'], request.form['phone']
            c.execute('INSERT OR IGNORE INTO users VALUES (?, ?, "")', (p, n))
            c.execute('UPDATE users SET name=? WHERE phone=?', (n, p))
            c.commit(); c.close(); session['p'] = p; return redirect('/')
        c.close(); return render_template_string(LOGIN)
    me = c.execute('SELECT * FROM users WHERE phone=?', (session['p'],)).fetchone()
    if not me: session.clear(); c.close(); return redirect('/')
    tab = request.args.get('tab', 'for_you')
    for f in [x for x in os.listdir(V_DIR) if x.lower().endswith(('.mp4','.webm','.mov'))]:
        if not c.execute('SELECT id FROM videos WHERE filename=?', (f,)).fetchone():
            c.execute('INSERT INTO videos (filename, uploader) VALUES (?, ?)', (f, session['p']))
    rows = c.execute('SELECT id, filename, uploader, likes, repost_of FROM videos ORDER BY id DESC').fetchall()
    vids = []
    for r in rows:
        is_f = c.execute('SELECT 1 FROM follows WHERE follower=? AND followed=?', (session['p'], r[2])).fetchone() is not None
        if tab == 'friends' and not is_f and r[2] != session['p']: continue
        ur = c.execute('SELECT name, avatar FROM users WHERE phone=?', (r[2],)).fetchone() or ('عضو', '')
        cs = c.execute('SELECT uname, text FROM comments WHERE vid_id=?', (r[0],)).fetchall()
        is_fav = c.execute('SELECT 1 FROM favs WHERE phone=? AND vid_id=?', (session['p'], r[0])).fetchone() is not None
        vids.append({'id':r[0], 'f':r[1], 'up':r[2], 'un':ur[0], 'av':ur[1], 'l':r[3], 'rep':r[4], 'cs':cs, 'is_f':is_f, 'is_fav':is_fav})
    c.commit(); c.close()
    return render_template_string(FEED, vids=vids, me=me, tab=tab)

@app.route('/google_login', methods=['POST'])
def g_login():
    em = request.form['g_email']
    name = em.split('@')[0]
    c = db(); c.execute('INSERT OR IGNORE INTO users VALUES (?, ?, "")', (em, name)); c.commit(); c.close()
    session['p'] = em; return redirect('/')

@app.route('/follow/<up>')
def follow(up):
    if 'p' in session:
        c = db()
        if c.execute('SELECT 1 FROM follows WHERE follower=? AND followed=?', (session['p'], up)).fetchone():
            c.execute('DELETE FROM follows WHERE follower=? AND followed=?', (session['p'], up))
        else: c.execute('INSERT INTO follows VALUES (?, ?)', (session['p'], up))
        c.commit(); c.close()
    return redirect('/')

@app.route('/repost/<int:vid_id>')
def repost(vid_id):
    if 'p' in session:
        c = db()
        orig = c.execute('SELECT filename FROM videos WHERE id=?', (vid_id,)).fetchone()
        me = c.execute('SELECT name FROM users WHERE phone=?', (session['p'],)).fetchone()
        if orig and me: c.execute('INSERT INTO videos (filename, uploader, repost_of) VALUES (?, ?, ?)', (orig[0], session['p'], me[0]))
        c.commit(); c.close()
    return redirect('/')

@app.route('/fav/<int:vid_id>')
def fav(vid_id):
    if 'p' in session:
        c = db()
        if c.execute('SELECT 1 FROM favs WHERE phone=? AND vid_id=?', (session['p'], vid_id)).fetchone():
            c.execute('DELETE FROM favs WHERE phone=? AND vid_id=?', (session['p'], vid_id))
        else: c.execute('INSERT INTO favs VALUES (?, ?)', (session['p'], vid_id))
        c.commit(); c.close()
    return redirect('/')

@app.route('/lives')
def lives():
    if 'p' not in session: return redirect('/')
    c = db(); ls = c.execute('SELECT * FROM lives').fetchall(); c.close()
    return render_template_string(LIVE_LIST, lives=ls)

@app.route('/start_live', methods=['POST'])
def start_live():
    if 'p' in session:
        c = db(); me = c.execute('SELECT name FROM users WHERE phone=?', (session['p'],)).fetchone()
        c.execute('INSERT OR REPLACE INTO lives VALUES (?, ?, ?)', (session['p'], me[0], request.form['title']))
        c.commit(); c.close(); return redirect('/watch_live/' + session['p'])
    return redirect('/')

@app.route('/watch_live/<lp>', methods=['GET', 'POST'])
def watch_live(lp):
    if 'p' not in session: return redirect('/')
    c = db()
    if request.method == 'POST' and request.form.get('t'):
        me = c.execute('SELECT name FROM users WHERE phone=?', (session['p'],)).fetchone()
        c.execute('INSERT INTO live_msgs (live_phone, uname, txt) VALUES (?, ?, ?)', (lp, me[0], request.form['t'])); c.commit()
    l = c.execute('SELECT * FROM lives WHERE phone=?', (lp,)).fetchone()
    if not l: c.close(); return redirect('/lives')
    ms = c.execute('SELECT uname, txt FROM live_msgs WHERE live_phone=?', (lp,)).fetchall(); c.close()
    return render_template_string(LIVE_ROOM, l=l, ms=ms, is_host=(session['p']==lp))

@app.route('/end_live')
def end_live():
    if 'p' in session:
        c = db(); c.execute('DELETE FROM lives WHERE phone=?', (session['p'],)); c.execute('DELETE FROM live_msgs WHERE live_phone=?', (session['p'],)); c.commit(); c.close()
    return redirect('/lives')

@app.route('/me')
def me_page():
    if 'p' not in session: return redirect('/')
    c = db(); me = c.execute('SELECT * FROM users WHERE phone=?', (session['p'],)).fetchone()
    favs = c.execute('SELECT v.filename FROM videos v JOIN favs f ON v.id=f.vid_id WHERE f.phone=?', (session['p'],)).fetchall(); c.close()
    return render_template_string(ME_HTML, me=me, favs=favs)

@app.route('/av', methods=['POST'])
def av():
    if 'p' in session and 'a' in request.files and request.files['a'].filename:
        f = request.files['a']; fn = f"av_{secure_filename(session['p'])}.jpg"; f.save(os.path.join(A_DIR, fn))
        c = db(); c.execute('UPDATE users SET avatar=? WHERE phone=?', (fn, session['p'])); c.commit(); c.close()
    return redirect('/me')

@app.route('/users')
def users():
    if 'p' not in session: return redirect('/')
    c = db(); us = c.execute('SELECT * FROM users WHERE phone!=?', (session['p'],)).fetchall(); c.close()
    return render_template_string(USERS_HTML, us=us)

@app.route('/chat/<op>', methods=['GET', 'POST'])
def chat(op):
    if 'p' not in session: return redirect('/')
    c = db()
    if request.method == 'POST' and request.form.get('t'):
        c.execute('INSERT INTO msgs (s, r, txt) VALUES (?, ?, ?)', (session['p'], op, request.form['t'])); c.commit()
    o = c.execute('SELECT * FROM users WHERE phone=?', (op,)).fetchone()
    ms = c.execute('SELECT s, txt FROM msgs WHERE (s=? AND r=?) OR (s=? AND r=?) ORDER BY id', (session['p'], op, op, session['p'])).fetchall(); c.close()
    return render_template_string(CHAT_HTML, o=o, ms=ms, me=session['p'])

@app.route('/up', methods=['POST'])
def up():
    if 'p' in session and 'v' in request.files and request.files['v'].filename:
        f = request.files['v']; fn = secure_filename(f.filename) or f"v_{len(os.listdir(V_DIR))+1}.mp4"
        f.save(os.path.join(V_DIR, fn))
        c = db(); c.execute('INSERT INTO videos (filename, uploader) VALUES (?, ?)', (fn, session['p'])); c.commit(); c.close()
    return redirect('/')

@app.route('/lk/<int:vid_id>', methods=['POST'])
def lk(vid_id):
    c = db(); c.execute('UPDATE videos SET likes=likes+1 WHERE id=?', (vid_id,))
    l = c.execute('SELECT likes FROM videos WHERE id=?', (vid_id,)).fetchone()[0]; c.commit(); c.close()
    return jsonify({'l': l})

@app.route('/cm/<int:vid_id>', methods=['POST'])
def cm(vid_id):
    if 'p' in session:
        t = request.get_json().get('t', '')
        if t:
            c = db(); un = c.execute('SELECT name FROM users WHERE phone=?', (session['p'],)).fetchone()[0]
            c.execute('INSERT INTO comments (vid_id, uname, text) VALUES (?, ?, ?)', (vid_id, un, t)); c.commit(); c.close()
    return jsonify({'ok': 1})

@app.route('/dl/<fn>')
def dl(fn):
    in_p, out_p = os.path.join(V_DIR, fn), os.path.join(W_DIR, 'BassamHamza_' + fn)
    if not os.path.exists(out_p):
        subprocess.run(['ffmpeg', '-y', '-i', in_p, '-vf', "drawtext=text='Bassam Hamza App':fontcolor=white:fontsize=28:box=1:boxcolor=black@0.6:x=(w-text_w)/2:y=h-60", '-c:a', 'copy', out_p], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    return send_from_directory(W_DIR if os.path.exists(out_p) else V_DIR, ('BassamHamza_' + fn) if os.path.exists(out_p) else fn, as_attachment=True)

@app.route('/out')
def out(): session.clear(); return redirect('/')

if __name__ == '__main__': app.run(host='0.0.0.0', port=5000)
