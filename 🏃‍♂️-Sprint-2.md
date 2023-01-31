# 🎨 Design
Link zu unserer Präsentation: https://docs.google.com/presentation/d/1qgQ9b2sS4t0_ub_36XoJvbZLuYn609EOWrI0jRwRrYo/edit?usp=sharing
# 📣 Issues
- Issue [Update frontend with a project and feature description](https://github.com/ID-Start-Winter22/chat-team-11/issues/48):
  - **Problem:** Die Website soll beschreiben wer Travy ist, wie er funktioniert und wer ihn gebaut hat.
  - **Lösung:** Hinzufügen von zwei Sektionen: "Unser Team" (Bilder von uns und Links zu GitHub und LinkedIn) und "Über Travy". Zu finden ist der Code in dem [./frontend/](https://github.com/ID-Start-Winter22/chat-team-11/tree/develop/frontend) Folder. Die Website [hier](https://cma5.de/travy) deployed.

- Issue [Add Travy's fictional story to the website](https://github.com/ID-Start-Winter22/chat-team-11/issues/55):
  - **Problem:** Um Travys digitales Zuhause besser zu gestalten, sollte man seine fiktive Geschichte auf der Website lesen können.
  - **Lösung:** Hinzufügen eines Buttons zu der "Über Travy" Sektion, mit dem der/die Nutzer/in die fiktive Geschichte von Travy togglen kann.

- Issue [Fix time](https://github.com/ID-Start-Winter22/chat-team-11/issues/57):
  - **Problem:** Die API gibt alle Zeiten um eine Stunde zu früh an.
  - **Lösung:** Anrechnung von einer Stunde an alle Zeiten, die von der API returned werden mittels der ``timedelta`` Funktion.
    ```python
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
  - **Problem:** Der/die Nutzer/in soll, nachdem er/sie eine Zugnummer eingegeben hat jederzeit erfragen, welche Stationen es auf der Strecke gibt. Dies hilft auch bei der Auswahl der Ein- und Ausstiegsstationen.
  - **Lösung:** Intents und NLU Examples für die Abfrage von Stationen und eine dazugehörige Custom Action welche die Stationen ausliest und sie dem Nutzer schickt:
    Der Intent ist [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/data/nlu.yml#L123-L128) zu finden.
    Link zur Custom Action: [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/actions/actions.py#L90-L105)

- Issue [Create intents and answers for single train informations](https://github.com/ID-Start-Winter22/chat-team-11/issues/47):
  - **Problem:** Der Nutzer soll Travy während der Reise nach spezifischen, einzelnen Zuginformationen fragen können (das Gleis und die Zeiten).
  - **Lösung:** Implementierung von Intents, NLU Examples und drei Custom Actions, die die Zugdatena auslesen und sie dem Nutzer schicken.
    Die Intents sind [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/data/nlu.yml#L130-L158) zu finden,
    Die Actions sind [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/84c07895173eae181a55f6c0829775a557ffeafd/rasa/actions/actions.py#L306-L353) zu finden.

- Issue [Implement solutions to the problems found in the user-tests.](https://github.com/ID-Start-Winter22/chat-team-11/issues/60):
  - **Problem:** Der Nutzer Tests haben folgende Probleme aufgezeigt:
    1. Travy kann simple Informationen aus langen Texten schlecht extrahieren.
    2. Travy kann mit viel Chit-Chat und Umgangssprache nicht umgehen.
    3. Travys Persönlichkeit ist formeller und nüchterner als beabsichtigt.
  - **Lösung:**
    1. längere NLU examples, [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/data/nlu.yml#L23-L30), [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/data/nlu.yml#L122) und [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/data/nlu.yml#L153-L154) zufinden
    2. mehr NLU Examples für Chit-Chat und Umgangssprache, [z.B. hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/data/nlu.yml#L120), [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/data/nlu.yml#L137-L143) und [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/data/nlu.yml#L152-L156) zufinden
    3. Änderung von ein paar Antworten, [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/actions/actions.py#L57), [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/domain.yml#L133), [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/domain.yml#L156) und [hier](https://github.com/ID-Start-Winter22/chat-team-11/blob/9f1bd001494ef34032c6dd5308d5b59e096bc14d/rasa/domain.yml#L101) zufinden