# ⬇️ Installation

### 1. installing the repository:
```
git clone git@github.com:ID-Start-Winter22/chat-team-11.git
```
navigate into the folder:
```
cd chat-team-11
```

### 2. installing the [rasa](https://rasa.com/) framework:
To install rasa follow [these](https://github.com/michaeleggers/RasaIntro) steps.

### 3. installing Python dependencies:
```
pip install -r requirements.txt
```
##### (no dependencies yet)

---

# 🤖 Running the chatbot backend

### 1. navigate to the [rasa](https://github.com/ID-Start-Winter22/chat-team-11/tree/main/rasa) folder:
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
### 1. navigate into the [train-monitoring](https://github.com/ID-Start-Winter22/chat-team-11/tree/main/train-monitoring] folder:
```
cd train-monitoring/
```

### 2. run server:
This has to be implemented as a CRON job.
Run monitoring (once for development):
```
python monitoring.py
```

---

# 💬 Running the chat frontend
### 1. navigate into the [frontend](https://github.com/ID-Start-Winter22/chat-team-11/tree/main/frontend) folder:
```
cd frontend/
```

### 2. start the webserver:

```
python -m http.server
```
The frontend is running on http://localhost:8000.


# 🚀 Deploy the chatbot on a AWS EC2 Instance
### 1. Preface
The Amazon EC2 Instance is configured with 8 GB RAM an 28GB Storage.
It has 2 additional open ports for the chatbot and the action server to communicate.

| Port | Function | 
| :------------- |:------------- |
| 5005 | Rasa Server | 
| 5055 | Rasa Action Server |

You can reach it via SSH, login command:
```shell
ssh -i "AmazonPeterServer.pem" ubuntu@ec2-34-251-35-212.eu-west-1.compute.amazonaws.com
```
Make sure, you are in the same folder as the private key when logging in.

### 2. Deployment
To make our lifes easier, we wrote a script located in [scripts](https://github.com/ID-Start-Winter22/chat-team-11/tree/develop/scripts) that automates the actions necessary.
```shell 
source startup.sh 
# After you start your server, run this to start rasa and the action server.
# The server will log it's output to ~/chat-team-11/rasa/out.log
```
```shell 
source setup.sh 
# After pulling the newest changes from develop, run this
```
```shell 
source repair.sh [IP]
# If index.html and script.js are set to a wrong IP (excluding localhost!),
# run this to assign them a new one
```










