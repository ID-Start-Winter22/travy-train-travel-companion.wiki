# 🎨 Design

Link zur Präsentation: https://docs.google.com/presentation/d/1qTbn6eKbJwxvi6kGCotef_AL1MmXroBnxhl36S9usiM/edit?usp=sharing

## 1. User Research
- Planung, Durchführung von 3-6 Interviews mit Nutzer:innen, die relevant für Euer Thema sind:
  - 5 Interviews:
    | Alter | Typ | 
    | :------------- |:------------- |
    | 20 | Vielfahrer | 
    | 19 | Wenigfahrer |
    | 20 | Gelegenheitsfahrer |
    | 26 | Wenigfahrer |
    | 54 | Pendler |
  - [Leitfaden](https://docs.google.com/presentation/d/1qTbn6eKbJwxvi6kGCotef_AL1MmXroBnxhl36S9usiM/edit#slide=id.g194c3970a79_2_52) in der Präsentation

- Stakeholder Map und Übersicht über Interviewpartner:innen:
  - [Map](https://miro.com/app/board/uXjVPKMy1zU=/?moveToWidget=3458764536840255295&cot=14) auf Miro
  - [Map](https://docs.google.com/presentation/d/1qTbn6eKbJwxvi6kGCotef_AL1MmXroBnxhl36S9usiM/edit#slide=id.g194c3970a79_1_37) in der Presentation

- Kurze Zusammenfassung der Ergebnisse und Personas:
  - [Ergebnisse](https://miro.com/app/board/uXjVPKMy1zU=/?moveToWidget=3458764537845523244&cot=14) auf Miro
  - Themen: Zugreiseänderungen, Navigation, Question Answering, Zusatzinformationen
  - Pains: Zugverspätungen, Informationsmangel, Organisationsmangel, Umständliche Benutzung Apps
  - Gains: Informationsorganisation, Informationsversorgung, Informationsselektion
  - Überraschendes: relativ hohe Akzeptanz von Chatbots, jüngere Leute kaufen TIckets am Automaten, viel Stress bei Zugfahrten

- Beschreibung des konkreten Problems, auf das ihr Euch konzentrieren wollt:
  > Wir können wir mit einem Chatbot Reisenden die Zugfahrt erleichtern?
  
## 2. Charakter des Chatbots
- Beschreibt, passend zur Zielgruppe, den Charakter Eures Chatbots:
  - Zielgruppe: Junge Erwachsene, die Viel- oder Wenigfahrer sind.
  - Charater: Hauptsächlich ernst, formell und respektvoll aber nicht zu nüchtern. Dazu vertrauenswürdig, freundlich und informativ.
  - [genauere Charaktereigenschaften](https://docs.google.com/presentation/d/1qTbn6eKbJwxvi6kGCotef_AL1MmXroBnxhl36S9usiM/edit#slide=id.g197b6f9e362_0_0) auf der Präsentation

- Gestaltet dazu eine Auswahl an 5-10 Chatbot Icons und wählt davon eines aus:
  - [Unsere Chatbot Icons](https://docs.google.com/presentation/d/1qTbn6eKbJwxvi6kGCotef_AL1MmXroBnxhl36S9usiM/edit#slide=id.g194c3970a79_2_69) auf der Präsentation
  - Gewinner: auf der Präsentation farblich umrandet

- Entwickelt Namensideen (5-10) und wählt eine davon aus:
  - Ideen: _Train Travel Companion_, _Trainy_, _Train Buddy_, _Train Pal_, _Loco_
  - Gewinner: _Train Travel Companion_

## 3. Verhalten des Chatbots

- Erstellt ein Storyboard zu Eurem Thema, dass Situationen darstellt, wie sich Euer Chatbot verhalten könnte:

  - [Storyboard 1](https://docs.google.com/presentation/d/1qTbn6eKbJwxvi6kGCotef_AL1MmXroBnxhl36S9usiM/edit#slide=id.g194c3970a79_2_79) auf der Präsentation
  - [Storyboard 2](https://docs.google.com/presentation/d/1qTbn6eKbJwxvi6kGCotef_AL1MmXroBnxhl36S9usiM/edit#slide=id.g19817f19a13_1_0) auf der Präsentation

# 👨‍💻 Informatik und Implementierung

## 1. Implementieren Sie einen ersten eigenen Chatbot als Team mit dem Framework [Rasa](https://rasa.com/docs/rasa/). 
  
  - Code auf dem main branch
  - [Anleitung](https://github.com/ID-Start-Winter22/chat-team-11/wiki/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BB-Install-and-run) zur Installation
  - Intents:
    | Intent | Beschreibung | Beispiel
    | :------------- | :------------- | :------------- |
    | give_train_id | Nutzer sagt dem Bot welchen Zug er/sie nehmen wird. | "Ich nehme den ICE621" |
    | get_train_id | Nutzer will an seine Zug ID erinnert werden. | "Wie heißt mein Zug?" |
    | check_status | Nutzer überprüft ob der Bot läuft mittel dem "Ping Pong" check (für Debugging). | "Ping" |
    | greet | Nutzer grüßt den Bot. | "Hallo!" |
    | ask_mood | Nutzer frägt den Bot wie es ihm geht. | "Wie geht's?" |
    | get_help | Nutzer möchte wissen wie er/sie den Bot bedient. | "WIe funktionierst du?" |

## 2. Planen Sie die Implementierung Ihrer Projektidee für Sprint 1 und darüber hinaus. 

- Issues für Sprint 1:
  [Issues](https://github.com/ID-Start-Winter22/chat-team-11/issues) auf unserer GitHub Repository

- geplante Themen:
  - Train Monitoring System (checkt ob sich Zugdaten von Chatbotnutzern ändern
  - Nutzung des Chatbots via WhatsApp durch Twilio
  - Antworten verfeinern
  - besserer Conversation Flow
  - System Diagramm:

<img src="https://storage.googleapis.com/cma5.de/images/program_architecture.jpeg" alt="drawing" style="height: 250px;"/>
