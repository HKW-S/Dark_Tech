---
title: Devlog 3
date: 2026-11-26
tags: Provocotype, Audio
type: 
tools:
status: DONE
cover: media/your-cover.png
highlight: Devlog 3
read: 3 min
---

Ik heb tijdens deze sprint vooral gewerkt aan TTS en STT modelen werkend te krijgen op de ESP. <br>

Dit is de hoofdloop van Teddy: wachten op "Hey Teddy", de vraag opnemen, omzetten naar tekst, naar het taalmodel sturen en het antwoord zin voor zin uitspreken.

```c
for (;;) { // For loop keeps running for ever
    // 1. Listen for "Hey Teddy"
    stt_engine_set_phrase(WAKE_SPELLINGS, n_spell);
    wait_for_wake(win);
    chime(880, 120);                    // "I'm listening"

    // 2. Record the question and turn it into text
    stt_engine_set_phrase(NULL, 0);
    const int n = record_utterance(pcm, MAX_Q);
    stt_result_t r;
    if (n == 0 || stt_engine_run(pcm, n, &r) != 0 || !r.text[0]) {
        chime(220, 300);                // didn't catch that
        continue;
    }

    // 3. Send the question to the LLM
    char *question = strdup(r.text);
    xQueueSend(q_question, &question, portMAX_DELAY);

    // 4. Speak the answer sentence by sentence (NULL = done)
    char *s;
    while (xQueueReceive(q_sentence, &s, portMAX_DELAY) == pdTRUE && s) {
        speak(s);
        free(s);
    }
    chime(440, 150);                    // done
}
```
<br>
Het wake word lekker laten lopen is moeilijk wegens het heel weinig training heeft gekregen. <br><br>

Het Speech-to-Text model dat ik gebruik is Citrinet-256 van Nvidia van ongeveer 6MB groot. <br>

Het Text-to-Speech model is sanoTTS nano variant van Ampixa en dit zorgt er voor dat het zo robotisch klinkt omdat alles op de esp zelf wordt gedaan.


![Audiofragment 1 - werken audio maar te luid](media/devlog-3-audio-1.wav)

![Audiofragment 2 - minder luid maar nog te robotisch](media/devlog-3-audio-2.wav)

![Video van Teddys brein](media/devlog-3-video.mp4)

---
