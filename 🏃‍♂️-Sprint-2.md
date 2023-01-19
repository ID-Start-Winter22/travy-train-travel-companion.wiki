# 🎨 Design
Link zu unserer Präsentation: https://docs.google.com/presentation/d/1qgQ9b2sS4t0_ub_36XoJvbZLuYn609EOWrI0jRwRrYo/edit?usp=sharing
# 📣 Issues
- Issue [Update frontend with a project and feature description](https://github.com/ID-Start-Winter22/chat-team-11/issues/48):
  - **Problem:** Die Website soll beschreiben wer Travy ist, wie er funktioniert und wer ihn gebaut hat.
  - **Lösung:** Hinzufügen von zwei Sektionen: "Unser Team" und "Über Travy"

- Issue [Add Travy's fictional story to the website](https://github.com/ID-Start-Winter22/chat-team-11/issues/55):
  - **Problem:** Um Travys digitales Zuhause besser zu gestalten, sollte man seine fiktive Geschichte auf der Website lesen können.
  - **Lösung:** Hinzufügen eines Buttons zu der "Über Travy" Sektion, mit dem der/die Nutzer/in die fiktive Geschichte von Travy togglen kann.

- Issue [Get info about Train Stations](https://github.com/ID-Start-Winter22/chat-team-11/issues/53):
  - **Problem:** Der/die Nutzer/in soll Travy fragen können welche Stationen der Zug abfährt (hauptsächlich um Demos zu erleichterns bei denen Nutzer/innen so tuen als würden sie einen Zug fahren aber die Stationen nicht wissen)
  - **Lösung:** Intents und Examples für die Abfrage von Stationen und eine dazugehörige Custom Action welche die Stationen ausliest und sie dem Nutzer schickt:
    ```yml
    - intent: which_train_stations
      examples: |
        - Welche Haltestellen gibt es?
        - Wo hält der Zug?
        - An welchen Stationen hält der Zug?
        - Welche Stationen gibt es?
    ```
    ```yml
    - rule: List all the train Stations
      steps:
        - intent: which_train_stations
        - action: action_return_stations
    ```
    Link zur Custom Action: [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/actions/actions.py#L90-L105)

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

- Issue [Begin implementation of the train-monitoring system](https://github.com/ID-Start-Winter22/chat-team-11/issues/12):
  - **Problem:** Wir brauchen ein System was alle n Minuten überprüft, ob sich die Zugdaten der Chatbotnutzer geändert haben.
  - **Lösung:**

- Issue [Fix train search for all train types](https://github.com/ID-Start-Winter22/chat-team-11/issues/13):
  - **Problem:** Für manche Zugarten (z.B. RB) gibt die API entweder gar nichts, Busse mit ähnlichen IDs oder Züge in anderen Ländern zurück.
  - **Lösung:** noch keine

- Issue [Begin implementation of the train-monitoring system](https://github.com/ID-Start-Winter22/chat-team-11/issues/12):
  - **Problem:** Wir brauchen ein System was alle n Minuten überprüft, ob sich die Zugdaten der Chatbotnutzer geändert haben.
  - **Lösung:**