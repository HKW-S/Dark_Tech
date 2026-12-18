---
title: Devlog 4
date: 2026-12-18
tags: API, Dashboard
type: 
tools: Python
status: DONE
cover: media/your-cover.png
highlight: Devlog 4
read: 4 min
---

Tijdens deze sprint heb ik vooral gewerkt aan een API voor Teddy. <br>
Met de API kan een dashboard (bijvoorbeeld op een iPad) live zien wat Teddy aan het doen is: of hij online is, wat er gevraagd wordt en hoe snel hij antwoord geeft. <br>

De API draait op de laptop en is geschreven in Python, alleen met de standaardbibliotheek. Er hoeft dus niks extra geïnstalleerd te worden. <br><br>

## Hoe Teddy de laptop vindt

Op een iPhone-hotspot verandert het adres van de laptop steeds, dus Teddy zoekt het zelf op. <br>
Teddy stuurt een bericht `TEDDY_DISCOVER` naar het hele netwerk en de API antwoordt met `TEDDY_API 8765`. Daarna weet Teddy waar hij zijn gegevens naartoe moet sturen. <br>

Dit is het stukje van de API dat antwoord geeft op Teddy:

```python
def discovery_responder(sock, http_port, stop):
    """Answer the board's broadcast TEDDY_DISCOVER with 'TEDDY_API <http port>'."""
    sock.settimeout(0.5)
    while not stop.is_set():
        try:
            data, addr = sock.recvfrom(256)        # wait for a message
        except (socket.timeout, OSError):
            continue
        if data.strip() == b"TEDDY_DISCOVER":      # is it Teddy looking for us?
            sock.sendto(f"TEDDY_API {http_port}".encode(), addr)   # "here I am"
```

Elke 5 seconden stuurt Teddy een "ik ben er nog"-bericht. Als de API 15 seconden niks hoort, staat Teddy op offline.

## Wat de API bijhoudt

- Of Teddy online is, met het wifisignaal en hoeveel geheugen er nog vrij is
- Elke vraag en elk antwoord, met hoe lang elke stap duurde (STT, het taalmodel en TTS)
- Elke keer dat Teddy wakker werd, en hoe zeker hij was dat hij "Hey Teddy" hoorde
- Keren dat Teddy bijna wakker werd, of wakker werd terwijl niemand iets vroeg

Dat laatste helpt mij met het wake-wordprobleem uit devlog 3. Nu kan ik precies zien hoe vaak Teddy het mist of per ongeluk wakker wordt. <br>

Alles wordt opgeslagen in een database op de laptop, zodat het er na een herstart nog is. Omdat daar ook de gesprekken in staan, blijft die database privé. <br>

Zo ziet één opgeslagen gesprek eruit:

```json
{
  "id": 42,
  "time": "2026-11-26T19:29:51.000Z",
  "question": "what time is it",
  "answer": "I don't have access to the current time, but you can check your phone.",
  "ok": true,
  "timing_ms": {
    "stt_ms": 439,
    "llm_first_ms": 307,
    "tts_ms": 3368,
    "total_ms": 6963
  }
}
```

## Live updates

Het dashboard hoeft niet steeds te vragen of er iets nieuws is. Met een livestream (Server-Sent Events) krijgt het dashboard een bericht zodra er iets gebeurt:

```js
const API = "http://172.20.10.2:8765";            // the laptop's address
const es = new EventSource(API + "/api/events");  // reconnects by itself

es.addEventListener("status", e => {
  const s = JSON.parse(e.data);
  showOnline(s.online, s.board.rssi);             // is Teddy online?
});
es.addEventListener("turn", e => addConversation(JSON.parse(e.data)));
es.addEventListener("wake", e => addWake(JSON.parse(e.data)));
```

---
