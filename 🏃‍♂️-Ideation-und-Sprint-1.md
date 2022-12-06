# 📣 Issues:

- Issue [Save initial train data](https://github.com/ID-Start-Winter22/chat-team-11/issues/5):
  - **Problem:** Wenn ein Nutzer dem Chatbot seinen Zug mitteilt, müssen die Zugdaten zusammen mit der conversation-id gespeichert werden.
  - **Lösung:**
    Die Zugdaten werden mit der conversation-id geindext und so im JSON Format abgespeichert. 
    Funktion um JSON Daten abzuspeichern:
    ```python
    def write_json(file_path: str, key: str, content: dict) -> None:
       previous_content = {}
       if os.path.getsize(file_path) > 0:
          with open(file_path, "r") as f:
             previous_content = json.load(f)

       previous_content[key] = content

       with open(file_path, "w") as f:
          json.dump(previous_content, f, indent=4)
    ```
    Aufarbeitung und Abspeicherung der Daten im Code: [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/d2fd50dd29ac5995f41a20046074060406880801/rasa/actions/actions.py#L83)

- Issue [Fix Time Output](https://github.com/ID-Start-Winter22/chat-team-11/issues/11):
  - **Problem:** Die Zug Abfahrts-/Ankunftszeiten der API response sind im Format ``2022-11-26T19:35:00.000Z`` und damit nicht sehr leserlich. Die Zeiten sind außerdem um eine Stunde hinterher (z.B. 14:30 statt 15:30)
  - **Lösung:**
  ```python
  from dateutil import parser 
  from datetime import date, timedelta
  import locale 

  locale.getlocale()
  locale.setlocale(locale.LC_TIME, "de_DE.UTF-8")
 
  def prettify_time(time):
    time = parser.parse(time)

    time_date = time.strftime("%Y-%m-%d")
    today = date.today()
    tomorrow = today + timedelta(days=1)
    date_tomorrow = tomorrow.strftime("%Y-%m-%d")
    date_today = today.strftime("%Y-%m-%d")

    if time_date == date_today:
        time_day_and_time = time.strftime("heute (%d.%m.%Y) um %-H:%M Uhr")
        return time_day_and_time
    elif time_date == date_tomorrow:
        time_day_and_time = time.strftime("morgen (%d.%m.%Y) um %-H:%M Uhr")
        return time_day_and_time
    else:    
        time_day_and_time = time.strftime("%A (%d.%m.%Y) um %-H:%M Uhr")
        return time_day_and_time
    ```

   

- Issue [Add bot answer if he doesn't understand the user message](https://github.com/ID-Start-Winter22/chat-team-11/issues/15):
  - **Problem:** Wenn ein Nutzer eine unsinnige Nachricht schreibt antwortet der Chatbot trotzdem mit einer der festgelegten Antworten, obwohl er dem Nutzer mitteilen sollte, dass er die Nachricht nicht verstanden hat.
  - **Lösung:** 
  Im config.yml müssen die pipeline und die policies angepasst werden. Der threshold des FallbackClassifiers muss auf 0.95 angepasst werden 
  um falsche Antworten um ein minimum zu veringern. 

  **config.yml**
  ```python
  pipeline:
   - name: WhitespaceTokenizer
   - name: RegexFeaturizer
   - name: LexicalSyntacticFeaturizer
   - name: CountVectorsFeaturizer
   - name: CountVectorsFeaturizer
      analyzer: char_wb
      min_ngram: 1
      max_ngram: 4
   - name: DIETClassifier
      epochs: 100
      constrain_similarities: true
   - name: EntitySynonymMapper
   - name: ResponseSelector
      epochs: 100
      constrain_similarities: true
   - name: FallbackClassifier
     threshold: 0.95

  policies:
   - name: RulePolicy
    core_fallback_threshold: 0.3
    core_fallback_action_name: "action_default_fallback"
    enable_fallback_prediction: true
  ```
  
  **rules.yml**
  ```python
  - rule: Ask the user to rephrase whenever they send a message with low NLU confidence
  steps:
  - intent: nlu_fallback
  - action: utter_failed
  ```
  **domain.yml**
  ```python
  utter_failed:
    - text: "Tut mir leid! Das hab ich leider nicht verstanden."
  ```

- Issue [Fix train search for all train types](https://github.com/ID-Start-Winter22/chat-team-11/issues/13):
  - **Problem:** Für manche Zugarten (z.B. RB) gibt die API entweder gar nichts, Busse mit ähnlichen IDs oder Züge in anderen Ländern zurück.
  - **Lösung:** noch keine

- Issue [Begin implementation of the train-monitoring system](https://github.com/ID-Start-Winter22/chat-team-11/issues/12):
  - **Problem:** Wir brauchen ein System was alle n Minuten überprüft, ob sich die Zugdaten der Chatbotnutzer geändert haben.
  - **Lösung:** noch keine

- Issue [Add intents and answers for small talk](https://github.com/ID-Start-Winter22/chat-team-11/issues/16):
  - **Problem:** Der Chatbot muss auf häufige Nachrichten (z.B. "Tschüss", "Danke", "Du bist so toll", ...) antworten können. 
  - **Lösung:** 
    Neue Intents für "Tschüss", "Danke", "Du bist toll":
    ```yml
    utter_chitchat/say_goodbye:
    - text: Tschüss, bis zum nächsten Mal! :)
    - text: Ich hoffe du hattest eine schöne Fahrt und bist bald!

    utter_chitchat/say_thank_you:
    - text: Gern geschehen!
    - text: Kein Problem!
    - text: Mach ich doch gerne!
    - text: Bitte!

    utter_chitchat/say_you_are_amazing:
    - text: Danke! Du bist auch super!
    - text: Danke! Das ist aber nett von dir!
    - text: Danke, ich weiß ;)
    ```

- Issue [Initial implementation of Twilio's WhatsApp API](https://github.com/ID-Start-Winter22/chat-team-11/issues/14):
  - **Problem:** Wir müssen herausfinden wie wir den Chatbot mittels Twilio über WhatsApp verfügbar machen können.
  - **Lösung:** noch keine
