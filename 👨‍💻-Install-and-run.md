# ⬇️ Installation

### 1. installing the repository:
```
git clone git@github.com:ID-Start-Winter22/chat-team-11.git
```
navigate into the folder:
```
cd chat-team-11
```

### 2. installing the [rasa]() framework:
To install rasa follow [these]() steps.

### 3. installing Python dependencies:
```
pip install -r requirements.txt
```
##### (no dependencies yet)

---

# 🤖 Running the chatbot backend

### 1. navigate to the [rasa](./rasa) folder:
```
cd rasa/
```

### 2. run the rasa server:
```
rasa run --cors "*" --enable-api
```
### 3. run the rasa action server:
```
rasa run actions
```

---

# 🚆 Running the train API monitoring server
### 1. navigate into the [train-monitoring](./train-monitoring] folder:
```
cd train-monitoring/
```

### 2. run server:
This has to be implemented as a CRON job.
Run monitoring (once for development):
```
python monitoring.py
---

# 💬 Running the chat frontend (temporary)
### 1. navigate into the [frontend](./frontend) folder:
```
cd frontend/
```

### 2. start the webserver:

```
python -m http.server
```
The frontend is running on http://localhost:8000.

