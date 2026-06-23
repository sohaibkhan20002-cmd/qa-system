# QA System — Django + Claude AI

## Project Structure
```
qa_system/
├── manage.py
├── run.sh              ← Yahan se start karein
├── requirements.txt
├── db.sqlite3          ← Database (auto-banta hai)
├── qa_system/          ← Project settings
│   ├── settings.py
│   └── urls.py
├── qa/                 ← Main app
│   ├── models.py       ← Database tables
│   ├── views.py        ← Backend logic
│   ├── urls.py         ← URL routing
│   └── admin.py        ← Admin panel config
└── templates/
    └── qa/
        ├── index.html      ← Chat UI
        └── dashboard.html  ← Stats dashboard
```

## Setup & Run
```bash
# 1. Requirements install karein
pip install -r requirements.txt

# 2. API key set karein
export ANTHROPIC_API_KEY='sk-ant-your-key-here'

# 3. Server start karein
bash run.sh
```

## Backend Flow
1. User question type karta hai → POST /api/ask/
2. Django validation karta hai
3. Cache check → agar mila toh seedha return
4. Claude API call → answer generate
5. Database mein save → cache mein store
6. Response client ko

## API Endpoints
- POST /api/ask/    → {question, session_id}
- GET  /api/stats/  → system statistics
- GET  /dashboard/  → visual dashboard
- GET  /admin/      → Django admin (admin/admin123)
