# ❗ Intents:
| intent | description |
| :------------- |:------------- |
| find_train | Extracts the train number and requests data about it from the API | 
| get_platform | Requests the platform number from the API |
| get_times | Requests the arrival, departure and delay from the API |
| get_platform_plan | Gets an image of the platform plan of the arrival/departure station |

| intent | explanation | example
| :------------- | :------------- | :------------- |
| give_train_id | User tells the bot which train he/she will take. | "Ich nehme den ICE621" |
| get_train_id | User wants to be reminded of his/her train ID. | "Wie heißt mein Zug?" |
| check_status | User does the "Ping Pong" check to verify if the bot is running (for debugging). | "Ping" |
| greet | User greets the bot. | "Hallo!" |
| ask_mood | User asks the bot how it feels. | "Wie geht's?" |
| get_help | User wants to know how to use the bot. | "WIe funktionierst du?" |

---

# 💬 Conversation flow:
The conversation flow graph is stored in [./rasa/graph.html](https://github.com/ID-Start-Winter22/chat-team-11/blob/main/rasa/graph.html).
To render it in the browser navigate into the ./rasa folder and execute:
```
python -m http.server 8080
```
The graph is now running on http://localhost:8080. Click on ``graph.html`` to open it.
<details>
  <summary>current conversation flow:</summary>
  <p>not implemented yet</p>
</details>