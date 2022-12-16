# 🎨 Design

- Link zur Design Präsentation: https://docs.google.com/presentation/d/1E51IrH_PNr595VNLLKGbY41COKqI6jCnKT3D5i1tYaQ/edit?usp=sharing

- Link zu Miro: https://miro.com/app/board/uXjVP-pEp8g=/?moveToWidget=3458764540026710204&cot=14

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
            time_day_and_time = time.strftime("heute (%d.%m.%Y) um %H:%M Uhr")
            return time_day_and_time
        elif time_date == date_tomorrow:
            time_day_and_time = time.strftime("morgen (%d.%m.%Y) um %H:%M Uhr")
            return time_day_and_time
        else:    
            time_day_and_time = time.strftime("%A (%d.%m.%Y) um %H:%M Uhr")
            return time_day_and_time
    ```

- Issue [Implement prettified timeoutput into existing bot answers](https://github.com/ID-Start-Winter22/chat-team-11/issues/32):
  - **Problem:** Die Funktion ``prettify_time()`` wurde erstellt, muss aber noch in den Bot implementiert werden.
  - **Lösung:**
    Implementierung der Funktion überall wo der Bot dem Nutzer Zeiten mitteilt (bisher nur in ``actions.py``):
    1. in der Action ``ActionStoreTrainData`` in Zeile [53](https://github.com/ID-Start-Winter22/chat-team-11/blob/5e48e2430a3e23c28dc255030bc44118d6952046/rasa/actions/actions.py#L53), [54](https://github.com/ID-Start-Winter22/chat-team-11/blob/5e48e2430a3e23c28dc255030bc44118d6952046/rasa/actions/actions.py#L54), [80](https://github.com/ID-Start-Winter22/chat-team-11/blob/5e48e2430a3e23c28dc255030bc44118d6952046/rasa/actions/actions.py#L80) und [85](https://github.com/ID-Start-Winter22/chat-team-11/blob/5e48e2430a3e23c28dc255030bc44118d6952046/rasa/actions/actions.py#L86)
    2. und in der Action ``ActionToTrigger`` in Zeile [122](https://github.com/ID-Start-Winter22/chat-team-11/blob/5e48e2430a3e23c28dc255030bc44118d6952046/rasa/actions/actions.py#L122) und [126](https://github.com/ID-Start-Winter22/chat-team-11/blob/5e48e2430a3e23c28dc255030bc44118d6952046/rasa/actions/actions.py#L126)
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
  - **Lösung:**
  Ansatz: Eine Funktion, welche alle gespeicherten Konversationen durchgeht und die Daten zu den dazugehörigen Zügen nochmal abruft. Die neuen Daten werden mit den bisher gespeicherten verglichen. Falls es Änderungen gibt, schickt der Bot eine Nachricht an den Nutzer, um ihn/sie zu informieren.<br/><br/>
Funktion zum Vergleich der Zugdaten: [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/5e48e2430a3e23c28dc255030bc44118d6952046/train-monitoring/monitoring.py#L33-L96)<br/><br/>
Automatische Nachrichten an den Nutzer: Damit der Bot aus eigener Initiative Nachrichten an den Nutzer schreiben kann muss man den ``trigger_intent`` Endpoint nutzen:
  1. Erstellung eines Intents, welcher getriggert werden kann:``notify_train_data_change``. Dieser Intent kann nicht durch den Nutzer getriggert werden sondern nur durch eine POST Request an ``http://localhost:5005/conversations/{conversation_id}/trigger_intent``. Der Body der Request muss den Namen des Intent spezifizieren und kann Daten mittels Entities mitgeben:
Funktion, um den Intent zu triggern:
     ```python
     def trigger_chatbot_message(conversation_id: str, train_entity_type: str, train_entity_value: str, output_channel: str="latest") -> None:
         trigger_intent_endpoint = f"http://localhost:5005/conversations/{conversation_id}/trigger_intent?output_channel={output_channel}"
         body = {
             "name": "notify_train_data_change",
             "entities": {
                 "train_entity_type": train_entity_type,
                 "train_entity_value": train_entity_value
             }
         }
    
         res = requests.post(trigger_intent_endpoint, data=json.dumps(body))
         if res.status_code != 200:
             logging.error(f"[ERROR] Couldn't notify user with conservation id '{conversation_id}! Error code {res.status_code}, reason: {res.reason}")
             return -1
     ```
  2. Erstellung von zwei Entities um Daten zur Zugänderung zu speichern:
     ```yml
     slots:
       # stores the type of train data that changed (e.g. "platform", "departure_delay", ...)
       train_entity_type:
         type: text
         influence_conversation: true
         mappings:
         - type: from_entity
           entity: train_entity_type

       # stores the value of train data that changed (e.g. "8", "2022-10-11T10:00:00T", ...)
       train_entity_value:
         type: text
         influence_conversation: true
         mappings:
         - type: from_entity
           entity: train_entity_value
     ```
     Diese Slots werden durch die POST Request an den ``trigger_intent`` Endpoint mit Entities befüllt und können so durch eine Action ausgelesen werden.
     Die Entity ``train_entity_type`` besagt, um was für eine Zugänderung es sich handelt (z.B. Gleisänderung oder Verpätung) und die Entity ``train_entity_value`` hält einen dazugehörigen Wert (z.B ``18`` als neuer Gleis oder ``2`` Minuten Verspätung).
  Möglicher Werte der ``train_entity_type`` Entity: "departure_delay", "arrival_delay", "platform_change", "cancellation".
  3. Eine Action die ausgeführt weden soll, wenn der Intent getriggert wird:
     ```yml
     - rule: Trigger intent for bot initiative.
       steps:
       - intent: notify_train_data_change
       - action: action_train_data_change
     ```
     Action Klasse: [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/5e48e2430a3e23c28dc255030bc44118d6952046/rasa/actions/actions.py#L112-L132)
     Abhängig davon was in der ``train_entity_entity`` stand schickt die Action eine Nachricht an den Nutzer.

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
  - **Lösung:** Issue wegen Problemen zurückgestellt (zu teuer)

- Issue [Create story for the "how are you" Intent](https://github.com/ID-Start-Winter22/chat-team-11/issues/40):
  - **Problem:** Der Bot kann bisher auf die Frage "Wie geht's?" nur antworte, soll aber auch eine Rückfrage stellen können und auf die Nutzerantwort reagieren können.
  - **Lösung:**
  Erstellung von zwei Storie. Eine für den "good mood" path und eine für den "bad mood" path:
    ```yml
    - story: ask good mood
      steps:
      - intent: ask_mood
      - action: utter_mood
      - intent: answer_good_mood
      - action: utter_reaction_good_mood

    - story: ask bad mood
      steps:
      - intent: ask_mood
      - action: utter_mood
      - intent: answer_bad_mood
      - action: utter_reaction_bad_mood
    ```

- Issue [Send platform plan to user](https://github.com/ID-Start-Winter22/chat-team-11/issues/43):
  - **Problem:** Wenn der Nutzer sein Gleis nicht finden kann, soll Travy ihm helfen in dem er ein Gleisplan schickt.
  - **Lösung:**

    Neuer Intent (bisher nur auch Anfragen zum Münchner HBF):
    ```yml
    - intent: get_platform_plan
      examples: |
        - Kannst du mir den Gleisplan von München schicken?
        - Kannst du mir den Gleisplan von München schicken?
        - Wo finde ich meinen Gleis in München?
        - ich finde meinen Gleis am Münchner HBF nicht!
        - wie komme ich zu Gleis 10 am Münchner HBF?
    ```
    Bot Antwort:
    ```yml
    utter_platform_plan:
    - text: "Hier ist der Gleisplan vom Münchner HBF:"
      image: https://images.gutefrage.net/media/fragen/bilder/wo-befindet-sich-im-muenchener-hbf-das-gleis-10-fluegelbahnhof/0_big.jpg?v=1478258160000
    ```
    [Bild Quelle](https://images.gutefrage.net/media/fragen/bilder/wo-befindet-sich-im-muenchener-hbf-das-gleis-10-fluegelbahnhof/0_big.jpg?v=1478258160000)
    
    Rule um den Intent an die Response to binden:
    ```yml
    - rule: Send image of Munich platform plan
    steps:
    - intent: get_platform_plan
    - action: utter_platform_plan
    ```

- Issue [Make frontend responsive](https://github.com/ID-Start-Winter22/chat-team-11/issues/20):
  - **Problem:** Wir brauchen ein Frontend, in dem unser Chatbot mittels einem Widget für Demos nutzbar ist und welches ansprechend ausschaut.
  - **Lösung:**
    Design der Website, Erstellung einer Farbpallette, Einbindung unseres Logos und Reverse-Engineering des Rasa Chat Widgets, um es an unseren Chatbot anzupassen.<br/><br/>
    Farbpallette:
     - Main Lila: #5c17e8
     - Secondary Lila: #8349e0
     - Status ONLINE Grün: #10de7d
     - Status OFFLINE Rot: #e93737

    Finales Logo: [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/theodor/assets/logo.svg).<br/>
    Der Frontend Code ist [hier](https://github.com/ID-Start-Winter22/chat-team-11/tree/develop/frontend) zufinden.

- Issue [Make Trainy publically available via Amazon AWS](https://github.com/ID-Start-Winter22/chat-team-11/issues/25):
  - **Problem:** Unser Chatbot und unsere Website müssen für Demos vom Internet aus nutzbar sein.
  - **Lösung:**

    Uns wurde eine AWS Zugang zur Verfügung gestellt, auf dem wir eine EC2 Instanz mit 2 virtuellen Kernen, 8GB Arbeitsspeicher und 28GB Festplattenspeicher konfiguriert haben. Zudem wurden folgende Ports geöffnet, um den Rasa Server und den Rasa Action Server betreiben zu können:

    | Port | Function | 
    | :------------- |:------------- |
    | 5005 | Rasa Server | 
    | 5055 | Rasa Action Server |

    Vorab: In den folgenden Beispielen wird unsere Server-IP als Umgebungsvariable/Platzhalter $ELIP dargestellt um bei eventuellen Änderungen die Gültigkeit der Dokumentation zu gewährleisten. Im Code wird diese wie folgt importiert:
    ```shell
    #import our IP ($ELIP)
    source ~/.env
    ```

    Das Frontend ist unter folgender Adresse erreichbar: [Travy](https://www.cma5.de/travy)

    Das Backend ist über SSH erreichbar :
    ```shell
    ssh -i "AmazonPeterServer.pem" ubuntu@ec2-XX-XXX-XX-XXX.eu-west-1.compute.amazonaws.com
    ```
    Dabei ist es wichtig, das Kommando im Ordner in dem der Private Key "AmazonPeterServer.pem" liegt auszuführen.
    
    Dann wird der Develop Branch auf den Server gecloned:
    ```bash
    git clone https://github.com/ID-Start-Winter22/chat-team-11.git
    git checkout develop
    ```

    Um die Rasa Abhängighkeiten zu installieren und die Server zum ersten Mal zu starten, wird das [provision.sh](https://github.com/ID-Start-Winter22/einfacherChatbot/blob/main/provision.sh) Skript aus dem Beispiel-Chatbot ["einfacherChatbot"](https://github.com/ID-Start-Winter22/einfacherChatbot) von [Michael Eggers](https://github.com/michaeleggers) ausgeführt und die Server-IP übergeben. Falls beim Kopieren der Files Ausführberechtigungen entfernt wurden, müssen diese vorher wieder hinzugefügt werden. Das gilt auch für alle kommenden Skripte, die hier vorgestellt werden.
    ```bash
    #Add execution rights to file
    chmod -x provision.sh

    #Execute script provision.sh with our server-IP
    source provision.sh $ELIP
    ```

    Da [provision.sh](https://github.com/ID-Start-Winter22/einfacherChatbot/blob/main/provision.sh) nur in index.html die IP Addresse von "localhost" auf die übergebene IP ändert und dann das File in das html-Verzeichnis des Servers (/var/www/html/) kopiert, muss dies auch noch mit unseren weiteren Website-Ressourcen durchgeführt werden. Da wir alle in einem Ordner sammeln, ist das recht schnell erledigt. Danach wird der HTML Server neu gestartet:
    ```bash
    #copy everything [*], including directorys [-r] to the apache2 server
    sudo cp -r * /var/www/html/

    #replace 'localhost' in the 'index.html' and 'scripts.html' with our server-IP
    cd /var/www/html/
    sudo sed -i -e "s/localhost/$ELIP/g" index.html
    sudo sed -i -e "s/localhost/$ELIP/g" scripts.js

    #restart html server
    sudo systemctl restart apache2
    ```

    Nun wird Rasa trainiert und mit dem Rasa Action Server gestartet. Der Bot ist jetzt aus dem Internet erreichbar. 
    Wir nutzen die Flags '--log-file out.log' um die Log-Files zu speichern und '--debug' um noch mehr logs als nur Fehlermeldungen zu generieren. Das hat sich schon in der Fehlersuche als hilfreich herausgestellt.
    ```bash
    #train rasa + run the rasa and the rasa action server
    #the rasa server puts it's logs into /home/ubuntu/chat-team-11/rasa/out.log
    cd ~/chat-team-11/rasa
    conda activate rasaenv
    rasa train
    screen -S rasa -d -m rasa run --cors "*" --enable-api --log-file out.log --debug
    screen -S rasa-actions -d -m rasa run actions
    ```

    
- Issue [Make a script, that automatically sets up the server after updating the branch](https://github.com/ID-Start-Winter22/chat-team-11/issues/26):
  - **Problem:** Die Befehlskette die im oben genannten Issue ausgeführt werden muss, ist recht lang und dementsprechend zeitaufwendig.
  - **Lösung:**
    
    **Serverupdate**

    Um uns das Serverupdate bei einem Codeupdate zu erleichtern, wurde ein Shellscript geschrieben ([setup.sh](https://github.com/ID-Start-Winter22/chat-team-11/blob/develop/scripts/setup.sh)) das diese Aufgaben bei Ausführung automatisch erledigt. Hierbei wurde auch teilweise auf Code von [provision.sh](https://github.com/ID-Start-Winter22/einfacherChatbot/blob/main/provision.sh) zugegriffen. Im Endeffekt wurde der Code größtenteils schon in der Erklärung zu Issue #20 beschrieben. 2 Punkte sind aber noch erwähnenswert:

    Anfangs werden die noch laufenden Rasa Server wieder heruntergefahren:
    ```bash
    #setup.sh

    #shutdown the rasa and the rasa-action server
    pkill screen
    [...]
    ```

    Die Dateien werden nicht wie in [provision.sh](https://github.com/ID-Start-Winter22/einfacherChatbot/blob/main/provision.sh) schon im git Ordner geändert, sondern erst im html-Server. Das hat den Vorteil, dass bei einer Server IP-Änderung die Files direkt wieder aus dem Ordner verwendet und mit unten aufgeführten Kommandos verändert werden können.
    ```bash
    [...]
    #replace 'localhost' in the 'index.html' and 'scripts.html' with our server-IP
    cd /var/www/html/
    sudo sed -i -e "s/localhost/$ELIP/g" index.html
    sudo sed -i -e "s/localhost/$ELIP/g" scripts.js
    [...]
    ```
    
    **Serverneustart**
    Um nach einem Serverneustart die Rasa Server schnell neu zu starten, wurde das Skript: [startup.sh](https://github.com/ID-Start-Winter22/chat-team-11/blob/develop/scripts/startup.sh) geschrieben. Es ist ein Überarbeitung von [start_rasa.sh](https://github.com/ID-Start-Winter22/einfacherChatbot/blob/main/start_rasa.sh) die von überall im Server gestartet werden kann und keine vorangegangenen Befehle braucht.
    ```bash
    #startup.sh - run the rasa and the rasa action server
    #the rasa server puts it's logs into /home/ubuntu/chat-team-11/rasa/out.log

    conda activate rasaenv
    cd /home/ubuntu/chat-team-11/rasa/
    screen -S rasa -d -m rasa run --cors "*" --enable-api --log-file out.log --debug
    screen -S rasa-actions -d -m rasa run actions
    ```

- Issue [Associate our AWS EC2 Instance with an elastic IP](https://github.com/ID-Start-Winter22/chat-team-11/issues/33):
  - **Problem:** Die IP unserer AWS EC2 VM darf sich nicht verändern, da wir auf den Server verlinken möchten und bei Serverneustart ein IP wechsel zusätzlichen Arbeitsaufwand mit sich bringt.
  - **Lösung:**
    Es wurde eine Elastic IP über AWS eingerichtet und mit unserer Instanz verbunden.
    Weitere Infos dazu [hier](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)