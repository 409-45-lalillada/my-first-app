import streamlit as st
import sqlite3, hashlib, secrets
from datetime import date, datetime, time
from pathlib import Path

DB_PATH = Path(__file__).with_name('infirmary.db')

st.set_page_config(page_title='Y.W. Infirmary Queue', page_icon='๐ฅ', layout='wide')

# ---------- Database ----------
def db():
    con = sqlite3.connect(DB_PATH, check_same_thread=False)
    con.row_factory = sqlite3.Row
    return con

def init_db():
    with db() as con:
        con.executescript('''
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE NOT NULL,
            password_hash TEXT NOT NULL,
            full_name TEXT NOT NULL,
            role TEXT NOT NULL DEFAULT 'user',
            user_type TEXT DEFAULT 'เธเธฑเธเน€เธฃเธตเธขเธ',
            grade TEXT DEFAULT '', class_no TEXT DEFAULT '', room TEXT DEFAULT '',
            created_at TEXT NOT NULL
        );
        CREATE TABLE IF NOT EXISTS appointments (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER NOT NULL,
            queue_no TEXT NOT NULL,
            service_type TEXT NOT NULL,
            symptom_text TEXT NOT NULL,
            symptom_detail TEXT DEFAULT '',
            severity TEXT NOT NULL,
            advice TEXT NOT NULL,
            appointment_date TEXT NOT NULL,
            appointment_time TEXT NOT NULL,
            status TEXT NOT NULL DEFAULT 'เธฃเธญเธ•เธฃเธงเธเธชเธญเธ',
            staff_note TEXT DEFAULT '',
            created_at TEXT NOT NULL,
            completed_at TEXT,
            FOREIGN KEY(user_id) REFERENCES users(id)
        );
        CREATE TABLE IF NOT EXISTS queue_history (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            appointment_id INTEGER NOT NULL,
            old_status TEXT, new_status TEXT NOT NULL,
            changed_by TEXT NOT NULL, changed_at TEXT NOT NULL,
            FOREIGN KEY(appointment_id) REFERENCES appointments(id)
        );
        ''')
        # Demo nurse account; change password before real deployment.
        nurse = con.execute('SELECT id FROM users WHERE username=?', ('nurse',)).fetchone()
        if not nurse:
            con.execute('INSERT INTO users(username,password_hash,full_name,role,user_type,created_at) VALUES(?,?,?,?,?,?)',
                        ('nurse', hash_pw('nurse1234'), 'เน€เธเนเธฒเธซเธเนเธฒเธ—เธตเนเธซเนเธญเธเธเธขเธฒเธเธฒเธฅ', 'nurse', 'เน€เธเนเธฒเธซเธเนเธฒเธ—เธตเน', now()))

def now(): return datetime.now().isoformat(timespec='seconds')
def hash_pw(password: str) -> str:
    salt = 'yrc-infirmary-v1'
    return hashlib.sha256((salt + password).encode()).hexdigest()
def verify_pw(password, saved): return secrets.compare_digest(hash_pw(password), saved)

def next_queue(con):
    prefix = datetime.now().strftime('%y%m%d')
    count = con.execute('SELECT COUNT(*) FROM appointments WHERE queue_no LIKE ?', (f'{prefix}-%',)).fetchone()[0] + 1
    return f'{prefix}-{count:03d}'

def add_history(con, appt_id, old, new, who):
    con.execute('INSERT INTO queue_history(appointment_id,old_status,new_status,changed_by,changed_at) VALUES(?,?,?,?,?)',
                (appt_id, old, new, who, now()))

init_db()

# ---------- Styling ----------
st.markdown('''<style>
.block-container {padding-top: 1.5rem; max-width: 1200px;}
.main-title {font-size:1.8rem;font-weight:800;color:#8f1558;}
.small-muted {color:#6b7280;font-size:.9rem;}
div[data-testid="stMetric"] {background:#fff7fb;border:1px solid #f1c8dc;padding:12px;border-radius:12px;}
</style>''', unsafe_allow_html=True)
st.markdown('<div class="main-title">๐ฅ Y.W. Infirmary Queue</div>', unsafe_allow_html=True)
st.caption('เธฃเธฐเธเธเธเธฑเธ”เธเธฃเธญเธเธญเธฒเธเธฒเธฃเน€เธเธทเนเธญเธเธ•เนเธเนเธฅเธฐเธเธญเธเธเธดเธงเน€เธเนเธฒเธฃเธฑเธเธเธฃเธดเธเธฒเธฃเธซเนเธญเธเธเธขเธฒเธเธฒเธฅ เนเธฃเธเน€เธฃเธตเธขเธเธขเธธเธเธฃเธฒเธเธงเธดเธ—เธขเธฒเธฅเธฑเธข')

if 'user' not in st.session_state: st.session_state.user = None

# ---------- Authentication ----------
def login_page():
    left, right = st.columns([1, 1])
    with left:
        st.subheader('เน€เธเนเธฒเธชเธนเนเธฃเธฐเธเธ')
        with st.form('login_form'):
            username = st.text_input('เธเธทเนเธญเธเธฑเธเธเธตเธเธนเนเนเธเน')
            password = st.text_input('เธฃเธซเธฑเธชเธเนเธฒเธ', type='password')
            submitted = st.form_submit_button('เน€เธเนเธฒเธชเธนเนเธฃเธฐเธเธ', use_container_width=True)
        if submitted:
            with db() as con:
                row = con.execute('SELECT * FROM users WHERE username=?', (username.strip(),)).fetchone()
            if row and verify_pw(password, row['password_hash']):
                st.session_state.user = dict(row)
                st.rerun()
            else: st.error('เธเธทเนเธญเธเธฑเธเธเธตเธเธนเนเนเธเนเธซเธฃเธทเธญเธฃเธซเธฑเธชเธเนเธฒเธเนเธกเนเธ–เธนเธเธ•เนเธญเธ')
    with right:
        st.subheader('เธชเธกเธฑเธเธฃเธชเธกเธฒเธเธดเธ')
        with st.form('register_form'):
            full_name = st.text_input('เธเธทเนเธญ-เธเธฒเธกเธชเธเธธเธฅ')
            user_type = st.selectbox('เธเธฃเธฐเน€เธ เธ—เธเธนเนเนเธเน', ['เธเธฑเธเน€เธฃเธตเธขเธ', 'เธเธฃเธน', 'เธเธธเธเธฅเธฒเธเธฃ'])
            c1, c2, c3 = st.columns(3)
            with c1: grade = st.text_input('เธเธฑเนเธ', placeholder='เธก.4')
            with c2: class_no = st.text_input('เน€เธฅเธเธ—เธตเน')
            with c3: room = st.text_input('เธซเนเธญเธ', placeholder='1')
            new_user = st.text_input('เธ•เธฑเนเธเธเธทเนเธญเธเธฑเธเธเธตเธเธนเนเนเธเน')
            p1 = st.text_input('เธ•เธฑเนเธเธฃเธซเธฑเธชเธเนเธฒเธ', type='password')
            p2 = st.text_input('เธขเธทเธเธขเธฑเธเธฃเธซเธฑเธชเธเนเธฒเธ', type='password')
            ok = st.form_submit_button('เธชเธฃเนเธฒเธเธเธฑเธเธเธต', use_container_width=True)
        if ok:
            if not all([full_name.strip(), new_user.strip(), p1]): st.error('เธเธฃเธธเธ“เธฒเธเธฃเธญเธเธเนเธญเธกเธนเธฅเธ—เธตเนเธเธณเน€เธเนเธเนเธซเนเธเธฃเธ')
            elif len(p1) < 6: st.error('เธฃเธซเธฑเธชเธเนเธฒเธเธเธงเธฃเธกเธตเธญเธขเนเธฒเธเธเนเธญเธข 6 เธ•เธฑเธงเธญเธฑเธเธฉเธฃ')
            elif p1 != p2: st.error('เธฃเธซเธฑเธชเธเนเธฒเธเธ—เธฑเนเธเธชเธญเธเธเนเธญเธเนเธกเนเธ•เธฃเธเธเธฑเธ')
            else:
                try:
                    with db() as con:
                        con.execute('INSERT INTO users(username,password_hash,full_name,role,user_type,grade,class_no,room,created_at) VALUES(?,?,?,?,?,?,?,?,?)',
                                    (new_user.strip(), hash_pw(p1), full_name.strip(), 'user', user_type, grade.strip(), class_no.strip(), room.strip(), now()))
                    st.success('เธชเธกเธฑเธเธฃเธชเธกเธฒเธเธดเธเธชเธณเน€เธฃเนเธ เธชเธฒเธกเธฒเธฃเธ–เน€เธเนเธฒเธชเธนเนเธฃเธฐเธเธเนเธ”เน')
                except sqlite3.IntegrityError: st.error('เธเธทเนเธญเธเธฑเธเธเธตเธเธตเนเธ–เธนเธเนเธเนเธเธฒเธเนเธฅเนเธง')
    st.info('เธเธฑเธเธเธตเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเนเธชเธณเธซเธฃเธฑเธเธ—เธ”เธฅเธญเธ: **nurse** / **nurse1234** โ€” เธเธงเธฃเน€เธเธฅเธตเนเธขเธเธฃเธซเธฑเธชเธเนเธฒเธเธเนเธญเธเนเธเนเธเธฒเธเธเธฃเธดเธ')

# ---------- Triage ----------
def assess(symptoms, detail):
    # Educational/demo rules only. This is not a medical diagnosis or substitute for clinical assessment.
    emergency = {'เธซเธฒเธขเนเธเธฅเธณเธเธฒเธ', 'เธซเธกเธ”เธชเธ•เธด/เนเธกเนเธฃเธนเนเธชเธถเธเธ•เธฑเธง', 'เน€เธเนเธเธซเธเนเธฒเธญเธเธฃเธธเธเนเธฃเธ', 'เธเธฑเธ', 'เน€เธฅเธทเธญเธ”เธญเธญเธเธกเธฒเธ'}
    moderate = {'เนเธเน', 'เธญเธฒเน€เธเธตเธขเธ', 'เธเธงเธ”เธ—เนเธญเธ', 'เธเธงเธ”เธจเธตเธฃเธฉเธฐ', 'เน€เธงเธตเธขเธเธจเธตเธฃเธฉเธฐ', 'เธเธฒเธ”เน€เธเนเธ/เธเนเธญเน€เธ—เนเธฒเนเธเธฅเธ'}
    if emergency.intersection(symptoms):
        return 'เธฃเธธเธเนเธฃเธ', 'เนเธเนเธเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเนเธซเนเธญเธเธเธขเธฒเธเธฒเธฅเธซเธฃเธทเธญเธเธนเนเนเธซเธเนเธ—เธฑเธเธ—เธต เนเธฅเธฐเธเธญเธเธงเธฒเธกเธเนเธงเธขเน€เธซเธฅเธทเธญเธเธธเธเน€เธเธดเธ เนเธกเนเธเธงเธฃเธฃเธญเธเธดเธงเนเธเธฃเธฐเธเธ'
    if moderate.intersection(symptoms):
        return 'เธเธฒเธเธเธฅเธฒเธ', 'เธเธงเธฃเนเธซเนเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเนเธซเนเธญเธเธเธขเธฒเธเธฒเธฅเธเธฃเธฐเน€เธกเธดเธเธญเธฒเธเธฒเธฃเนเธ”เธขเน€เธฃเนเธง เธซเธฒเธเธญเธฒเธเธฒเธฃเนเธขเนเธฅเธเนเธซเนเนเธเนเธเธเธนเนเนเธซเธเนเธ—เธฑเธเธ—เธต'
    return 'เธเนเธญเธข', 'เนเธเธฃเธ”เธฃเธญเธฃเธฑเธเธเธฃเธดเธเธฒเธฃเธ•เธฒเธกเธเธดเธง เนเธฅเธฐเนเธเนเธเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเนเธซเธฒเธเธญเธฒเธเธฒเธฃเน€เธเธฅเธตเนเธขเธเนเธเธฅเธเธซเธฃเธทเธญเธฃเธธเธเนเธฃเธเธเธถเนเธ'

STATUS = ['เธฃเธญเธ•เธฃเธงเธเธชเธญเธ', 'เธขเธทเธเธขเธฑเธเธเธดเธงเนเธฅเนเธง', 'เธเธณเธฅเธฑเธเนเธซเนเธเธฃเธดเธเธฒเธฃ', 'เน€เธชเธฃเนเธเธชเธดเนเธ', 'เธขเธเน€เธฅเธดเธ']

def user_portal(user):
    st.subheader('เธซเธเนเธฒเธซเธฅเธฑเธเธเธนเนเธฃเธฑเธเธเธฃเธดเธเธฒเธฃ')
    st.write(f"เธขเธดเธเธ”เธตเธ•เนเธญเธเธฃเธฑเธ **{user['full_name']}** ยท {user['user_type']}")
    tab1, tab2, tab3 = st.tabs(['๐“ เธเธฃเธฐเน€เธกเธดเธเธญเธฒเธเธฒเธฃเนเธฅเธฐเธเธญเธเธเธดเธง', '๐ซ เธเธดเธงเธเธญเธเธเธฑเธ', '๐‘ค เธเนเธญเธกเธนเธฅเธชเนเธงเธเธ•เธฑเธง'])
    with tab1:
        st.markdown('#### เนเธเธเธเธฃเธฐเน€เธกเธดเธเธญเธฒเธเธฒเธฃเน€เธเธทเนเธญเธเธ•เนเธ')
        with st.form('booking_form'):
            symptoms = st.multiselect('เน€เธฅเธทเธญเธเธญเธฒเธเธฒเธฃเธ—เธตเนเธเธณเธฅเธฑเธเธเธ (เน€เธฅเธทเธญเธเนเธ”เนเธกเธฒเธเธเธงเนเธฒ 1 เธเนเธญ)',
                ['เนเธเน', 'เนเธญ', 'เน€เธเนเธเธเธญ', 'เธเนเธณเธกเธนเธ', 'เธเธงเธ”เธจเธตเธฃเธฉเธฐ', 'เน€เธงเธตเธขเธเธจเธตเธฃเธฉเธฐ', 'เธเธงเธ”เธ—เนเธญเธ', 'เธญเธฒเน€เธเธตเธขเธ', 'เธ—เนเธญเธเน€เธชเธตเธข', 'เธเธฒเธ”เน€เธเนเธ/เธเนเธญเน€เธ—เนเธฒเนเธเธฅเธ', 'เธเธทเนเธ/เธเธฑเธ', 'เธซเธฒเธขเนเธเธฅเธณเธเธฒเธ', 'เธซเธกเธ”เธชเธ•เธด/เนเธกเนเธฃเธนเนเธชเธถเธเธ•เธฑเธง', 'เน€เธเนเธเธซเธเนเธฒเธญเธเธฃเธธเธเนเธฃเธ', 'เธเธฑเธ', 'เน€เธฅเธทเธญเธ”เธญเธญเธเธกเธฒเธ', 'เธญเธทเนเธ เน'])
            detail = st.text_area('เธฃเธฒเธขเธฅเธฐเน€เธญเธตเธขเธ”เน€เธเธดเนเธกเน€เธ•เธดเธก', placeholder='เธฃเธฐเธเธธเธฃเธฐเธขเธฐเน€เธงเธฅเธฒเธ—เธตเนเธกเธตเธญเธฒเธเธฒเธฃเธซเธฃเธทเธญเธเนเธญเธกเธนเธฅเธ—เธตเนเธ•เนเธญเธเธเธฒเธฃเนเธเนเธเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเน')
            service = st.radio('เธเธฃเธฐเน€เธ เธ—เธเธฃเธดเธเธฒเธฃ', ['เธ•เธฃเธงเธเธฃเธฑเธเธฉเธฒเธ—เธตเนเธซเนเธญเธเธเธขเธฒเธเธฒเธฅ', 'เธฃเธฑเธเธขเธฒ/เธเธญเธฃเธฑเธเธเธณเนเธเธฐเธเธณ'], horizontal=True)
            c1, c2 = st.columns(2)
            with c1: appt_date = st.date_input('เธงเธฑเธเธ—เธตเนเธ•เนเธญเธเธเธฒเธฃเธฃเธฑเธเธเธฃเธดเธเธฒเธฃ', min_value=date.today())
            with c2: appt_time = st.selectbox('เน€เธงเธฅเธฒเธ—เธตเนเธ•เนเธญเธเธเธฒเธฃ', ['09:00', '09:30', '10:00', '10:30', '11:00', '11:30', '12:00', '13:00', '13:30', '14:00', '14:30', '15:00'])
            consent = st.checkbox('เธขเธทเธเธขเธฑเธเธงเนเธฒเธเนเธญเธกเธนเธฅเธ—เธตเนเธเธฃเธญเธเน€เธเนเธเธเธงเธฒเธกเธเธฃเธดเธ เนเธฅเธฐเธขเธดเธเธขเธญเธกเนเธซเนเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเนเนเธเนเธเนเธญเธกเธนเธฅเน€เธเธทเนเธญเธเธฑเธ”เธเธฒเธฃเธเธฒเธฃเธฃเธฑเธเธเธฃเธดเธเธฒเธฃ')
            submit = st.form_submit_button('เธเธฃเธฐเน€เธกเธดเธเธญเธฒเธเธฒเธฃเนเธฅเธฐเธชเนเธเธเธณเธเธญเธเธญเธเธเธดเธง', use_container_width=True)
        if submit:
            if not symptoms: st.error('เธเธฃเธธเธ“เธฒเน€เธฅเธทเธญเธเธญเธฒเธเธฒเธฃเธญเธขเนเธฒเธเธเนเธญเธข 1 เธฃเธฒเธขเธเธฒเธฃ')
            elif not consent: st.error('เธเธฃเธธเธ“เธฒเธขเธทเธเธขเธฑเธเธเธฒเธฃเนเธเนเธเนเธญเธกเธนเธฅเธเนเธญเธเธชเนเธเธเธณเธเธญ')
            else:
                severity, advice = assess(symptoms, detail)
                with db() as con:
                    qno = next_queue(con)
                    cur = con.execute('''INSERT INTO appointments(user_id,queue_no,service_type,symptom_text,symptom_detail,severity,advice,appointment_date,appointment_time,status,created_at)
                    VALUES(?,?,?,?,?,?,?,?,?,?,?)''', (user['id'], qno, service, ', '.join(symptoms), detail, severity, advice, appt_date.isoformat(), appt_time, 'เธฃเธญเธ•เธฃเธงเธเธชเธญเธ', now()))
                    add_history(con, cur.lastrowid, None, 'เธฃเธญเธ•เธฃเธงเธเธชเธญเธ', user['username'])
                st.success(f'เธชเนเธเธเธณเธเธญเธชเธณเน€เธฃเนเธ เธซเธกเธฒเธขเน€เธฅเธเธเธดเธงเธเธญเธเธเธธเธ“เธเธทเธญ {qno}')
                if severity == 'เธฃเธธเธเนเธฃเธ': st.error('เธเนเธญเธเธงเธฃเธฃเธฐเธงเธฑเธ: เธญเธฒเธเธฒเธฃเธ—เธตเนเน€เธฅเธทเธญเธเธกเธตเธชเธฑเธเธเธฒเธ“เน€เธ•เธทเธญเธ เธญเธขเนเธฒเธฃเธญเธเธดเธงเนเธเนเธญเธ เนเธซเนเนเธเนเธเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเนเธซเธฃเธทเธญเธเธนเนเนเธซเธเนเธ—เธฑเธเธ—เธต')
                else: st.info(f'เธเธฅเธเธฑเธ”เธเธฃเธญเธเน€เธเธทเนเธญเธเธ•เนเธ: **{severity}** โ€” {advice}')
                st.rerun()
    with tab2:
        with db() as con:
            rows = con.execute('SELECT * FROM appointments WHERE user_id=? ORDER BY id DESC', (user['id'],)).fetchall()
        if not rows: st.info('เธขเธฑเธเนเธกเนเธกเธตเธเธฃเธฐเธงเธฑเธ•เธดเธเธฒเธฃเธเธญเธเธเธดเธง')
        for r in rows:
            with st.container(border=True):
                c1, c2, c3 = st.columns([1, 2, 1])
                c1.metric('เธซเธกเธฒเธขเน€เธฅเธเธเธดเธง', r['queue_no'])
                c2.write(f"**{r['service_type']}**")
                c2.caption(f"{r['appointment_date']} เน€เธงเธฅเธฒ {r['appointment_time']} ยท เธฃเธฐเธ”เธฑเธเธเธฑเธ”เธเธฃเธญเธ: {r['severity']}")
                c3.write(f"เธชเธ–เธฒเธเธฐ: **{r['status']}**")
                st.caption(f"เธญเธฒเธเธฒเธฃ: {r['symptom_text']}")
                if r['staff_note']: st.info(f"เธซเธกเธฒเธขเน€เธซเธ•เธธเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเน: {r['staff_note']}")
                if r['status'] in ['เธฃเธญเธ•เธฃเธงเธเธชเธญเธ', 'เธขเธทเธเธขเธฑเธเธเธดเธงเนเธฅเนเธง']:
                    if st.button('เธขเธเน€เธฅเธดเธเธเธณเธเธญ', key=f"cancel_{r['id']}"):
                        with db() as con:
                            con.execute("UPDATE appointments SET status='เธขเธเน€เธฅเธดเธ' WHERE id=? AND user_id=?", (r['id'], user['id']))
                            add_history(con, r['id'], r['status'], 'เธขเธเน€เธฅเธดเธ', user['username'])
                        st.rerun()
    with tab3:
        st.write('**เธเธทเนเธญ-เธเธฒเธกเธชเธเธธเธฅ:**', user['full_name'])
        st.write('**เธเธฃเธฐเน€เธ เธ—เธเธนเนเนเธเน:**', user['user_type'])
        st.write('**เธเธฑเนเธ:**', user['grade'] or '-')
        st.write('**เน€เธฅเธเธ—เธตเน:**', user['class_no'] or '-')
        st.write('**เธซเนเธญเธ:**', user['room'] or '-')

# ---------- Nurse dashboard ----------
def nurse_portal(user):
    st.subheader('เนเธ”เธเธเธญเธฃเนเธ”เน€เธเนเธฒเธซเธเนเธฒเธ—เธตเนเธซเนเธญเธเธเธขเธฒเธเธฒเธฅ')
    with db() as con:
        all_rows = con.execute('''SELECT a.*,u.full_name,u.user_type,u.grade,u.class_no,u.room FROM appointments a JOIN users u ON a.user_id=u.id ORDER BY a.appointment_date DESC,a.appointment_time ASC,a.id ASC''').fetchall()
    today = date.today().isoformat()
    today_rows = [r for r in all_rows if r['appointment_date'] == today and r['status'] != 'เธขเธเน€เธฅเธดเธ']
    m1,m2,m3,m4 = st.columns(4)
    m1.metric('เธเธดเธงเธงเธฑเธเธเธตเน', len(today_rows))
    m2.metric('เธฃเธญเธ•เธฃเธงเธเธชเธญเธ', sum(r['status']=='เธฃเธญเธ•เธฃเธงเธเธชเธญเธ' for r in today_rows))
    m3.metric('เธเธณเธฅเธฑเธเนเธซเนเธเธฃเธดเธเธฒเธฃ', sum(r['status']=='เธเธณเธฅเธฑเธเนเธซเนเธเธฃเธดเธเธฒเธฃ' for r in today_rows))
    m4.metric('เน€เธชเธฃเนเธเธชเธดเนเธ', sum(r['status']=='เน€เธชเธฃเนเธเธชเธดเนเธ' for r in today_rows))
    f1,f2 = st.columns(2)
    with f1: chosen_date = st.date_input('เน€เธฅเธทเธญเธเธงเธฑเธเธ—เธตเน', value=date.today(), key='nurse_date').isoformat()
    with f2: status_filter = st.selectbox('เธเธฃเธญเธเธชเธ–เธฒเธเธฐ', ['เธ—เธฑเนเธเธซเธกเธ”'] + STATUS)
    filtered = [r for r in all_rows if r['appointment_date']==chosen_date and (status_filter=='เธ—เธฑเนเธเธซเธกเธ”' or r['status']==status_filter)]
    st.markdown('#### เธฃเธฒเธขเธเธฒเธฃเธเธดเธง')
    if not filtered: st.info('เนเธกเนเธเธเธฃเธฒเธขเธเธฒเธฃเธเธดเธงเธ•เธฒเธกเน€เธเธทเนเธญเธเนเธ')
    for r in filtered:
        with st.container(border=True):
            a,b,c = st.columns([2,2,2])
            a.markdown(f"**{r['queue_no']} ยท {r['full_name']}**")
            a.caption(f"{r['user_type']} {r['grade']} เน€เธฅเธเธ—เธตเน {r['class_no']} เธซเนเธญเธ {r['room']}")
            b.write(f"{r['appointment_time']} ยท {r['service_type']}")
            b.write(f"เธญเธฒเธเธฒเธฃ: {r['symptom_text']}")
            b.write(f"เธฃเธฐเธ”เธฑเธเธเธฑเธ”เธเธฃเธญเธ: **{r['severity']}**")
            c.write(f"เธชเธ–เธฒเธเธฐเธเธฑเธเธเธธเธเธฑเธ: **{r['status']}**")
            with st.expander('เธฃเธฒเธขเธฅเธฐเน€เธญเธตเธขเธ”เนเธฅเธฐเธเธฑเธ”เธเธฒเธฃเธเธดเธง'):
                st.write(r['advice'])
                if r['symptom_detail']: st.write('เธฃเธฒเธขเธฅเธฐเน€เธญเธตเธขเธ”เน€เธเธดเนเธกเน€เธ•เธดเธก:', r['symptom_detail'])
                with st.form(f"manage_{r['id']}"):
                    new_status = st.selectbox('เน€เธเธฅเธตเนเธขเธเธชเธ–เธฒเธเธฐ', STATUS, index=STATUS.index(r['status']))
                    note = st.text_input('เธซเธกเธฒเธขเน€เธซเธ•เธธเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเน', value=r['staff_note'] or '')
                    save = st.form_submit_button('เธเธฑเธเธ—เธถเธเธเธฒเธฃเธเธฑเธ”เธเธฒเธฃเธเธดเธง')
                if save:
                    with db() as con:
                        con.execute('UPDATE appointments SET status=?,staff_note=?,completed_at=? WHERE id=?',
                                    (new_status, note, now() if new_status=='เน€เธชเธฃเนเธเธชเธดเนเธ' else None, r['id']))
                        if new_status != r['status']: add_history(con, r['id'], r['status'], new_status, user['username'])
                    st.success('เธเธฑเธเธ—เธถเธเธเนเธญเธกเธนเธฅเนเธฅเนเธง')
                    st.rerun()
    st.markdown('#### เธชเธฃเธธเธเธเนเธญเธกเธนเธฅเธเธฒเธฃเน€เธเนเธเธเนเธงเธข')
    if all_rows:
        import pandas as pd
        df = pd.DataFrame([dict(เธงเธฑเธเธ—เธตเน=r['appointment_date'], เธเธดเธง=r['queue_no'], เธเธนเนเธฃเธฑเธเธเธฃเธดเธเธฒเธฃ=r['full_name'], เธญเธฒเธเธฒเธฃ=r['symptom_text'], เธฃเธฐเธ”เธฑเธ=r['severity'], เธชเธ–เธฒเธเธฐ=r['status']) for r in all_rows])
        st.dataframe(df, use_container_width=True, hide_index=True)
        st.download_button('เธ”เธฒเธงเธเนเนเธซเธฅเธ”เธเนเธญเธกเธนเธฅเน€เธเนเธ CSV', df.to_csv(index=False).encode('utf-8-sig'), 'infirmary_report.csv', 'text/csv')

# ---------- App routing ----------
if st.session_state.user is None:
    login_page()
else:
    user = st.session_state.user
    with st.sidebar:
        st.markdown(f"### {user['full_name']}")
        st.caption('เน€เธเนเธฒเธซเธเนเธฒเธ—เธตเน' if user['role']=='nurse' else 'เธเธนเนเธฃเธฑเธเธเธฃเธดเธเธฒเธฃ')
        if st.button('เธญเธญเธเธเธฒเธเธฃเธฐเธเธ', use_container_width=True):
            st.session_state.user = None
            st.rerun()
    if user['role'] == 'nurse': nurse_portal(user)
    else: user_portal(user)

st.divider()
st.caption('เธ•เนเธเนเธเธเน€เธเธทเนเธญเธเธฒเธฃเธจเธถเธเธฉเธฒ | เธเธฅเธเธฑเธ”เธเธฃเธญเธเนเธกเนเนเธเนเธเธฒเธฃเธงเธดเธเธดเธเธเธฑเธขเธ—เธฒเธเธเธฒเธฃเนเธเธ—เธขเน | เธเธงเธฃเนเธซเนเน€เธเนเธฒเธซเธเนเธฒเธ—เธตเนเธ•เธฃเธงเธเธชเธญเธเธเนเธญเธเนเธซเนเธเธฃเธดเธเธฒเธฃ')
