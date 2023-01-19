# 🎨 Design
Link zu unserer Präsentation: https://docs.google.com/presentation/d/1qgQ9b2sS4t0_ub_36XoJvbZLuYn609EOWrI0jRwRrYo/edit?usp=sharing
# 📣 Issues
- Issue [Update frontend with a project and feature description](https://github.com/ID-Start-Winter22/chat-team-11/issues/48):
  - **Problem:** Die Website soll beschreiben wer Travy ist, wie er funktioniert und wer ihn gebaut hat.
  - **Lösung:** Hinzufügen von zwei Sektionen: "Unser Team" und "Über Travy"

- Issue [Add Travy's fictional story to the website](https://github.com/ID-Start-Winter22/chat-team-11/issues/55):
  - **Problem:** Um Travys digitales Zuhause besser zu gestalten, sollte man seine fiktive Geschichte auf der Website lesen können.
  - **Lösung:** Hinzufügen eines Buttons zu der "Über Travy" Sektion, mit dem der/die Nutzer/in die fiktive Geschichte von Travy togglen kann.

- Issue [Fix time](https://github.com/ID-Start-Winter22/chat-team-11/issues/57):
  - **Problem:** Die API gibt alle Zeiten um eine Stunde zu früh an.
  - **Lösung:** Anrechnung von einer Stunde an alle Zeiten, die von der API returned werden.
    ```python
    # Nutzung der "timedelta" Funktion, um eine Stunde anzurechnen:
    time = parser.parse(time) + timedelta(hours=1)
    ```

- Issue [Implement "from station - to station" routing](https://github.com/ID-Start-Winter22/chat-team-11/issues/46):
  - **Problem:** Der/die Nutzer/in soll angeben können von welcher Station aus er losfährt und zu welcher Station er möchte. Der Bot ist zuvor immer von Anfang- bis Endstation ausgegangen.
  - **Lösung:**
    1. Implementierung einer Rasa ``Form``, die die Abfahrts- und Ankunftsstation abfrägt und dazugehörige Entities/Slots, [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/domain.yml#L51-L68) zu finden.
    2. Validierung der Form mit einer Custom Action, [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/actions/actions.py#L109-L277) zu finden (anschauen auf eigene Gefahr).
    3. Nutzung von Fuzzy String Matching, um die von dem Nutzer angegebene Station auf die Liste der Stationen in der API zu matchen. Das ist nötig, da der/die Nutzer/in fast nie die Station genau so angibt wie in der Liste oder sich verschreiben kann (zB "München" statt "München Hauptbahnhof" oder "Frnkfrut" statt "Frankfurt(Main) Hauptbahnhof"), [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/actions/api_functions.py#L73-L91) zu finden.
    4. Handlen von allen möglichen "Sad Paths":
       - gibt Ankunftsstation vor der Abfahrtstation an
       - gibt für die Ankunfts- und Abfahrtstation die gleiche Station an
       - schreibt nur "Frankfurt" obwohl es "Frankfurt(Fern) Flughafen" und "Frankfurt(Main) Hauptbahnhof" gibt (Travy fragt in diesem Fall nach welche Station gemeint ist)

- Issue [Get info about Train Stations](https://github.com/ID-Start-Winter22/chat-team-11/issues/53):
  - **Problem:** Der/die Nutzer/in soll Travy fragen können welche Stationen der Zug abfährt (hauptsächlich um Demos zu erleichterns bei denen Nutzer/innen so tuen als würden sie einen Zug fahren aber die Stationen nicht wissen)
  - **Lösung:** Intents und NLU Examples für die Abfrage von Stationen und eine dazugehörige Custom Action welche die Stationen ausliest und sie dem Nutzer schickt:
    Der Intent ist [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/data/nlu.yml#L123-L128) zu finden.
    Link zur Custom Action: [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/actions/actions.py#L90-L105)

- Issue [Create intents and answers for single train informations](https://github.com/ID-Start-Winter22/chat-team-11/issues/47):
  - **Problem:** Der Nutzer soll Travy während der Reise nach spezifischen, einzelnen Zuginformationen fragen können (den Gleis und die Zeitn).
  - **Lösung:** Implementierung von Intents, NLU Examples und drei Custom Actions, die die Zugdatena auslesen und sie dem Nutzer schicken.
    Die Intents sind [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/data/nlu.yml#L130-L158) zu finden,
    Die Actions sind [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/actions/actions.py#L306-L353) zu finden.

# 📣 Issues

- Issue [Implement "from station - to station" routing](https://github.com/ID-Start-Winter22/chat-team-11/issues/46):
  - **Problem:** Als Nutzer möchte ich Travy mitteilen an welcher Station ich ein und aussteigen kann.
  - **Lösung:**
    Die Stationsinformationen werden aus der API Response in die UserData.json Datei abgespeichert. Mit einer Action wird Ein- und Ausstieg erfragt und daraus resultierend eine Ausgabe erzeugt.    
    Funktion um JSON Daten abzuspeichern:
    ```python
    "Hier ine bisschen Python code"
    ```
    Den Hauptcode findet man hier: [hier](https://github.com/ID-Start-Winter22/chat-team-11/commit/24154a6bba9ab12c09755376dc811253e9f3b995)
    Im nachhinein wurden noch Fixes implementiert, die im Folgenden beschrieben werden.

- Issue [Fix Time Output](https://github.com/ID-Start-Winter22/chat-team-11/issues/11):
  - **Problem:** Falls der Nutzer Zuginformationen vergisst, wollen wir die Möglichkeit geben, diese einzeln zu erfragen. 
  - **Lösung:**
    Es wurden Intents hinzugefügt, die diese Aufgaben bewerkstelligen.
    ```python
    class ActionGivePlatform(Action):
        def name(self) -> Text:
            return "action_give_platform"

        def run(self, dispatcher, tracker, domain):
            train_data = load_json("../data/user_data.json")

            if tracker.sender_id not in train_data:
                response_message = "Bitte sag mir zuerst welchen Zug du nimmst!"
            else:
                response_message = f"Dein Zug fährt bei Gleis **{train_data[tracker.sender_id]['platform']}** ab."

            dispatcher.utter_message(response_message)
            return []



    class ActionGiveArrivalTime(Action):
        def name(self) -> Text:
            return "action_give_arrival_time"

        def run(self, dispatcher, tracker, domain):
            train_data = load_json("../data/user_data.json")

            if tracker.sender_id not in train_data:
                response_message = "Bitte sag mir zuerst welchen Zug du nimmst!"
            else:
                response_message = f"Dein Zug kommt {prettify_time(train_data[tracker.sender_id]['actualArrivalTime'])} an."

            dispatcher.utter_message(response_message)
            return []



    class ActionGiveDepartureTime(Action):
        def name(self) -> Text:
            return "action_give_departure_time"

        def run(self, dispatcher, tracker, domain):
            train_data = load_json("../data/user_data.json")

            if tracker.sender_id not in train_data:
                response_message = "Bitte sag mir zuerst welchen Zug du nimmst!"
            else:
                response_message = f"Dein Zug fährt {prettify_time(train_data[tracker.sender_id]['actualDepartureTime'])} ab."

            dispatcher.utter_message(response_message)
            return []
    ```

    Den ganzen Code findet man hier: [hier] (https://github.com/ID-Start-Winter22/chat-team-11/commit/b9f308dd2f2d2b000513292711dd315706987dff)

- Issue [Update frontend with a project and feature description](https://github.com/ID-Start-Winter22/chat-team-11/issues/48):
  - **Problem:** Als Nutzer möchte ich mehr über Travy auf der Webseite erfahren.
  - **Lösung:**
    Wir haben Bilder von uns, eine About-Section und die Travy Story eingefügt.  
    Zu finden ist der Code in der index.html oder deployed: [hier](https://cma5.de/travy)

- Issue [Get info about Train Stations](https://github.com/ID-Start-Winter22/chat-team-11/issues/53):
  - **Problem:** Als Nutzer möchte ich wissen, welche Stationen es auf meiner Strecke gibt.
  - **Lösung:**
    Es wurde sowohl eine Action, als auch Action Optionen in der FormValidationAction implementiert.
    Diese extrahiert aus der userdata.json die existierenden Stationen und gibt sich als message aus.
    So kann man, nachdem man eine Zugnummer eingegeben hat jederzeit erfragen, welche Stationen es auf der Strecke gibt. Dies hilft auch bei der Auswahl der Ein- und Ausstiegsstationen.
    In folgendem Commit wurde das ganze implementiert: [hier](https://github.com/ID-Start-Winter22/chat-team-11/commit/24154a6bba9ab12c09755376dc811253e9f3b995)

