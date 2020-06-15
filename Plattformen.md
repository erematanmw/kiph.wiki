# KI

# Chatbot-Plattformen (SaaS)
### Flow.ai https://flow.ai/
* gestestet von MR
* unterstützt 10 Sprachen (auch Deutsch - aber (noch) keine Templates auf Deutsch verfügbar)
* Freemium; freie Version ist auf 50 Sessions monatlich beschränkt, mit Flow.ai-Branding versehen und ermöglicht keine Kollaboration, keinen Export und Import.
* Man kann Gesprächsverläufe ("Flows") gestalten, "Intents" definieren (Listen von Schlüsselwörtern und Phrasen, die ein bestimmtes Verhalten hervorrufen sollen und deren "Verständnis" mit NLP unterstützt wird), "Entity Types" definieren (Begriffsklassen) und programmierbare "Actions" hinzufügen. Neben Analytics gibt es auch die Möglichkeit, erfolgte Konversationen anzusehen und (bei Bedarf) manuell einzugreifen.
* unterstützt verschiedene Ausgabe-Plattformen ("Channels": Website, WhatsApp, FB Messenger, Telegram, RCS/Android, API und "Other")
* Ersteindruck MR: sehr vielversprechend
### Hubert https://hubert.ai/
* gestestet von MR
* präsentiert sich als "The world's smartest feedback bot!"
* Chatbot als Ersatz für Umfragen (für die Bereiche Customer Experience, Human Resources sowie Education & Teaching)
* Kostenpflichtig, Gratis-Test mit 50  (14 Tage?)
* Schwedisches Produkt; unterstützte Sprachen: Englisch, Schwedisch, Deutsch (in Entwicklung)
* Chat erfolgt im Browserfenster (nur Textchat)
* bietet unterschiedliche Chat-Templates (aktuell 3 recht einfache für den Education-Bereich; keine Gestaltungsmöglichkeit!), die Auswertung erfolgt mithilfe einer Textanalyse-Engine
* individueller Link und QR-Code zur "Umfrage" wird zur Verfügung gestellt
* Eindruck MR: sehr simpel, zu eingeschränkt (Sprache, vorgefertigter Gesprächsverlauf etc.)

### Pandorabots https://home.pandorabots.com
* gestestet von MR
* kostenlos zu testen (Sandbox); weitere Features (API Access, Chat Widget and Landing Page, 3rd Party Channels etc.) sind kostenpflichtig
* ältere bzw. reife Lösung; präsentiert sich als die "leading conversational AI platform"; zeichnet auch für den relativ bekannten [Mitsuku-Chatbot](https://www.pandorabots.com/mitsuku/) verantwortlich
* verarbeitet sowohl Texteingabe als auch gesprochene Sprache; unterstützt mehrere Sprachen
* wird mittels AIML-Files (Artificial Intelligence Markup Language) oder visuellem Editor (Intents Tree und Chat Design) befüllt/bearbeitet; kostenlose Bibliotheken zum Weiterverwenden auf Github verfügbar (z. B. [Rosie](https://github.com/pandorabots/rosie)) oder importierbar 
* kostenloser [Udemy-Kurs](https://www.udemy.com/course/artificial-intelligence-markup-language/) als Einstieg in AIML
* Github-Integration für Versionierung und Kollaboration an AIML-Files; können aber auch heruntergeladen und lokal bearbeitet werden
* visuelle Editoren: Intents Tree (Baumdiagramm) und Chat Design, zusätzlich Online-Texteditor für AIML
* Live-Testmöglichkeit
* Eindruck MR: scheint recht solide, sympathischer und äußerst flexibler Ansatz (AIML), Editoren sind etwas hakelig

### Microsoft QnA Maker https://www.qnamaker.ai
* getestet von MR
* erstellt aus unterschiedlichen Ressourcen (aus URLs, pdf- und docx-Dateien mittels automatischer Extraktion oder aus tsv- oder xlsx-Dateien) oder mittels Frage-Antwort-Paaren im Web-Editor einen einfachen Bot
* bietet zusätzlich umfangreiche Smalltalk-Bibliotheken in verschiedenen Sprachen
* bietet eine Testmöglichkeit und einfache Veröffentlichung (als Bot-Service) am Microsoft-Azure-Portal
* Eindruck MR: funktioniert sehr gut, sehr einfach gehalten im Vergleich zum recht komplexen Microsoft Bot Service

### Chatfuel https://chatfuel.com/
* getestet von MR (März und Mai 2020)
* ausschließlich für Facebook Messenger; Login für Chatfuel nur mit Facebook-Account möglich, benötigt eine Facebook-Page
* Chat mit Chatfuel-Bots benötigen ebenfalls einen Facebook-Account (Messenger)
* Anleitung und Hilfestellung: [Udemy-Kurs](https://www.udemy.com/course/chatfuel-complete-guide-messenger-bots/), [Dokumentation](https://docs.chatfuel.com/en/), YouTube-Channel, Blog und Facebook-Gruppe
* recht intuitiv aufgebaut - Bots werden in Form von Blöcken ("Automations") mit verschiedenen Elementen (Text, Bild/Gallery, Audio, Video) zusammengestellt, weitere Elemente (Verarbeitung von User-Daten, Daten-Export/-Import, Such-Plugins etc.) und vordefinierte Flows bzw. komplette Bot-Templates sind verfügbar.
* Texteingaben der NutzerInnen können mittels "AI" erkannt werden; diese muss mittels Regeln trainiert werden.
* Weitere Funktionen: menschlicher Live-Chat-Einstieg, Analytics, mit speziellen Attributen versehbare Nutzerlisten, Akquise neuer NutzerInnen durch Webseitenintegration ("Plugin" für normale Websiten, Facebook Page oder eigene Landing Page), Facebook Ads und "Re-Engagement"-Maßnahmen (Messages versenden etc.)

### ManyChat https://manychat.com
* getestet von MR (März und Mai 2020)
* Funktionsumfang vergleichbar mit Chatfuel; optisch, von den Bezeichnungen und vom Aufbau her anders
* Marketing-Instrument: "Broadcasts"
* grafischer Flow Builder oder einfacherer Basic Builder für das Konversationsdesign

### MobileMonkey https://mobilemonkey.com
* getestet von MR (Mai 2020)
* Login mit Facebook-Account (Voraussetzung); zusätzlich muss eine Facebook-Page eingerichtet bzw. verknüpft und berechtigt werden
* einige Bot-Templates verfügbar (vornehmlich für kommerzielle Unternehmen)
* Spezialität: Marketing, Leadgenerierung (z. B. über Follower der Facebook-Seite, Facebook Ads oder Landing Pages)
* Chat-Kanäle: Facebook Messenger oder Webseite-Widget (via Facebook Messenger oder OmniChat: hauseigene Lösung, kein Login zum Chatten erforderlich)
* "Inbox" mit Chatverläufen und Live-Chat-Möglichkeit. Basale Nutzerdaten von Facebook-Messenger-Chats (Name, Geschlecht, Sprache, Zeitzone, Facebook-Profilseite etc.) sowie einige Dienst-spezifische Daten werden protokolliert (Konversationszeiten), aber auch frei erstellbare Notizen bzw. frei definierbare Tags und Attribute können eingegeben werden
* "Audiences": Nutzer*innen können in spezielle Gruppen unterteilt werden
* einfacher Bot Builder mit der Möglichkeit, Chatbots im Dialog- oder im Q&A-Format zu gestalten (keine Intents)
* Marketing-Tools: "Drip Campaigns", "Chat Blaster", "RSS Blaster" und "Connections" (Anbindung an andere Systeme)

### Botsify https://botsify.com
* noch zu testen
* Spezialität: Human Handover and Takeover
* Feature: Chatbot for Education

### ChatterOn https://www.chatteron.io
* getestet von MR; Eindruck: besticht durch Einfachheit, bietet aber dennoch umfangreiche Gestaltungsmöglichkeiten
* Indisches Produkt, scheint mit [Leena AI](https://leena.ai/) (AI-powered HR Assistant) zusammenzuhängen
* "Build Chat bots in under 5 minutes! The best AI platform for building chat bots." [https://chatteron.io, 04.03.2020]
* Login mit Google-, Facebook- und Github-Account oder selbst erstelltem ChatterOn-Account möglich
* freie Nutzung bis zu 15.000 Messages pro Monat (Startup plan), danach $0,001 pro Message (Business plan)
* Spezialitäten: Chatbot-Vorlagen (7 Templates: E-commerce, Image Filter, Hotel Booking, Movie Tickets, News feed, Survey, Pick up lines sowie "leerer" Bot), jeweils mit vordefinierten Intents (allerdings rein englischsprachig)
* Interaktionsformate des Bots: Text mit optionalen Buttons, Card-Carousel, Foto, Video, File; jeweils statisch (vordefiniert) oder dynamisch (mittels APIs/Webhooks generiert); jeweils mit optionalen Quick Replies (vordefinierten Antwortmöglichkeiten)
* Ausgabekanäle: Webseite (Embed-Code mit umfassenden Gestaltungsmöglichkeiten), Facebook Messenger und Workplace
* Visueller Editor ("Flow Builder") zur Erstellung und Verknüpfung von Gesprächs-"Modulen", Definition von Intents, Entities und Parametern (Context)
* weitere Features: Überwachen des Chatverlaufs und manuelles Eingreifen; Analytics; Monetization/Werbung mithilfe der RadBot Advertising API; Backup-Möglichkeit (Backups sind allerdings nicht herunterladbar)
* Anleitung: [Dokumentation](https://docs.chatteron.io/), Video-Einführungen, Demo-Bot

### Landbot.io http://landbot.io/
* getestet von MR; Eindruck: äußerst intuitiv und sympathisch gestaltet
* Mindmap-artiger Flow-Editor (Gesprächselemente werden auf einer Leinwand platziert, Verknüpfungen/Verbindungen für Verläufe können bearbeitet werden)
* nur strukturierte Gespräche, keine Freitext-Eingaben (Chat) vorgesehen - keine Intents nötig;
* Buttons und Fragetypen (Name, Text, E-Mail, Zahlen, Rating, Picture choice etc.)
* praktische Einführungs-"Tour" mit den basalen Funktionen
* Basic/Advanced-Bereiche im Editor
* Bot kann bei Bedarf auch mit komplexeren Funktionen ausgestattet werden ("Power-ups", z. B. Bedingungen, nutzerspezifische Variablen etc.) oder an andere Web-Dienste angebunden werden
* zusätzlich fertige, anpassbare Templates verfügbar
* praktische, übersichtliche Analytics
Kanäle: Web (optisch schön gestaltbar, verschiedene Darstellungsmöglichkeiten), WhatsApp, Facebook Messenger; andere Kanäle via API
* Preview-Funktion
* Freemium-Preismodell (gratis: 100 Chats/Monat und 30 Blocks/Bot)

### SAP Conversational AI https://cai.tools.sap/
* getestet von MR
* sehr aufgeräumte Lösung (wird in der Detailbearbeitung dann etwas komplexer)
* Pricing unklar - aktuell keine Limits beim Basis-Account erkennbar
* Besonderheit: Community-orientiert aufgebaut, einfaches Teilen von Bots mit Nutzer*innen, Organisationen und Teams (öffentlich oder privat); "Forks" von ganzen Bots sowie einzelnen Skills, Intents (zusätzlich Suchfunktion) und Entities; flexibleres Instrument als starre Bot-Templates
* Versionierung von Bots, Readme für Skills
* umfangreiche [Dokumentation](https://help.sap.com/viewer/product/SAP_CONVERSATIONAL_AI)

### Google Dialogflow https://dialogflow.com/
* "Dialogflow ist eine NLU-Plattform (Natural Language Understanding), mit der Sie auf einfache Weise eine dialogorientierte Benutzeroberfläche erstellen und in mobile Apps, Webanwendungen, Geräte, Bots, Sprachdialogsysteme usw. einbinden können." https://cloud.google.com/dialogflow/docs [10.03.2020]
* Text- oder Audioeingabe möglich, unterstützt mehr als 20 Sprachen
* weitere Features: 40 vordefinierte Agents, integrierter Code-Editor (Cloud Functions für Firebase ), Wissensconnectors (Antworten werden aus bestehenden Daten und Wissensbeständen extrahiert), automatisierter Telefondienst (Beta), Sentimentanalyse, Verbindung mit Smart- und IoT-Geräten (vgl. https://cloud.google.com/dialogflow [10.03.2020)]
* Umfangreiche Dokumentation (auch auf Deutsch) mit Videos: https://cloud.google.com/dialogflow/docs

### Microsoft [Azure Bot Service](https://azure.microsoft.com/de-de/services/bot-service/) und [Bot Framework](https://dev.botframework.com/)
* Framework und Tools für die Bot-Erstellung (SDK); die Bots können auf dem [Azure-Portal](https://portal.azure.com/#home) gehostet werden (Bot Service)
* umfangreiches "Ökosystem" (siehe https://github.com/microsoft/botframework-sdk#bot-framework-ecosystem) mit Komponenten, die miteinander kombiniert werden können; Bots können direkt im Azure-Portal oder mithilfe von frei verfügbaren C#-/JavaScript-/Python-Vorlagen erstellt werden
* gut dokumentiert (https://docs.microsoft.com/de-de/azure/bot-service/?view=azure-bot-service-4.0)

### IBM Watson Assistant https://www.ibm.com/cloud/watson-assistant/
* noch zu testen
* Spezialität: Hardware- und Software-Integration (Internet of Things)

### Ada https://www.ada.support/
* Schwerpunkt auf kommerziellen Kundenservice (customer experience)
* Demo nur auf Nachfrage

# Chatbots zum Selbsthosten (Programmbibliotheken)

### Hubot https://hubot.github.com/
* Node.js-basiert, wird durch Scripts (für "Fähigkeiten") und Adapters (für Kommunikationsplattformen/"Backends") erweitert

### Botkit https://botkit.ai/
* "Botkit: Building Blocks for Building Bots" (https://botkit.ai/docs/v4/ [18.12.2019])
* "An open source developer tool for building chat bots, apps and custom integrations for major messaging platforms." (https://botkit.ai [18.12.2019])
* Each Botkit bot is actually a Node.js app, made up of the Botkit core library, a basic web server, and the application logic and plugins that combine to make your bot special. (https://botkit.ai/getstarted.html [18.12.2019])
* wurde 2018 von Microsoft aufgekauft, Teil des [Microsoft Bot Framework](https://dev.botframework.com/)
* bietet auch eine grafische Oberfläche an ("Botkit CMS")

### Botpress https://botpress.com/
* "Botpress is a flexible, fully on-prem chatbot platform for enterprises to automate conversations & workflows."
* vor kurzem (bis 01/2020) lag die Betonung noch auf Open Source (https://botpress.io/), nun auf Enterprise Services; Grundidee: eine Art Wordpress für Bots (siehe Summary unter https://botpress.com/learn/how-to)
* populärste Open-Source-Bot-Plattform (https://github.com/botpress/botpress)
* Komplettpaket (keine externen Abhängigkeiten); kann lokal (Windows, MacOS, Linux), on premises oder in der Cloud gehostet werden, Basis-Version (Community Plan/Edition) kostenfrei erhältlich, Pro Edition mit weiteren Features gegen Bezahlung (Rollen, Branding, Support etc.; später auch Hosting geplant)
* enthält NLU-Engine (mit Unterstützung von über 20 Sprachen), Admin-Dashboard zur Verwaltung bzw. "Studio" zum Trainieren und Testen des Bots, grafischen Flow-Editor, Chat-Emulator(en), Unterstützung verschiedener Chat-Plattformen/Channels
* Weitere Module sind verfügbar bzw. können selbst entwickelt werden

### ChatterBot https://chatterbot.readthedocs.io/en/stable/index.html, https://github.com/gunthercox/ChatterBot
* Beispiel für eine Python-Bot-Bibliothek
* "ChatterBot is a machine-learning based conversational dialog engine build in Python which makes it possible to generate responses based on collections of known conversations."
* Sprachunabhängig, Machine-Learning-basiert
* startet völlig untrainiert, kann aber mit bestehenden Korpora trainiert werden (chatterbot-corpus package)

### Telegram Bots https://core.telegram.org/bots

### Rasa https://rasa.com/
* [Open Source](https://github.com/RasaHQ)
* "Rasa Open Source is a machine learning framework for automated text and voice-based conversations. Rasa X is a tool that helps you build, improve, and deploy AI Assistants that are powered by the Rasa Open Source framework."
* Rasa Open Source besteht aus zwei Komponenten: NLU ("Rasa NLU is an open-source natural language processing tool for intent classification, response retrieval and entity extraction in chatbots.") und Core ("Rasa Core is a dialogue engine for building AI assistants."); NLU-Komponente kann auch unabhängig genutzt werden
* in Python geschrieben, steht unter der Apache-2.0-Linzenz
* Rasa Open Source kann on Premises oder in der Cloud (Amazon S3, Google Cloud Storage, Microsoft Azure Storage) gehostet werden
* Rasa Open Source und Rasa X sind gratis verfügbar, "Rasa Enterprise" ist kostenpflichtig (bietet Analytics, Role-based access control, Multiple deployment environments, Single Sign-On, Service Level Agreements, Deployment and Installation Support und Expert Support)
* ausführliche [Dokumentation](https://rasa.com/docs/), [YouTube-Anleitungen](https://www.youtube.com/channel/UCJ0V6493mLvqdiVwOKWBODQ) und [Community/Forum](https://forum.rasa.com/) verfügbar

# Chat-Plattformen (= Kanäle/Channels, wo Bots operieren)

### Slack
### Facebook Messenger
* API bzw. "Messenger Platform" seit 2016
* äußerst liberal in Bezug auf Bots - Bots sind sehr willkommen
### Telegram
### Whatsapp
* Business App für Kleinunternehmen (https://www.whatsapp.com/business)
* Business API für mittlere und große Unternehmen (https://www.whatsapp.com/business/api; kommerziell, nicht ohne weiteres nutzbar)
* WhatsApp Business Solution Providers (https://faq.whatsapp.com/en/smba/26000239/?category=5245263)
### MS Teams (Anleitung: https://docs.microsoft.com/en-us/microsoftteams/platform/bots/what-are-bots), bevorzugt mit MS Bot Framework
### Alexa (Skills); Google Assistant (bevorzugt mit Dialogflow)
### Webseite/Widget

# Spracherkennung / NLP (Natural Language Processor/Processing), NLU (Understanding)
### Microsoft LUIS (Language Understanding): https://www.luis.ai/home
### Amazon Lex (Service zur Erstellung von Konversationsschnittstellen für Sprache und Text): https://aws.amazon.com/de/lex/
### https://wit.ai/ (open and extensible natural language platform for developers)
### Dialogflow https://dialogflow.com/ (Google)

# Automatisierung
* Chat-Automatisierung (z. B. mit [Olark](https://www.olark.com/))