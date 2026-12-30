# Narra

Lettore EPUB per Android con lettura ad alta voce **offline**: voci neurali (Kokoro, Piper) che girano sul telefono, senza abbonamenti e senza server.

## Installazione

1. Apri la pagina [Releases](../../releases/latest) dal telefono e scarica il file `narra-….apk` dell'ultima versione.
2. Aprilo: Android chiederà di consentire l'installazione da questa fonte (browser o file manager).
3. Al primo ascolto Narra ti propone di scaricare le voci dalle **Impostazioni** (Kokoro ~350 MB, Piper ~67 MB): meglio in Wi-Fi.

Requisiti: Android 12 o successivo, processore a 64 bit (arm64).

## Cosa fa

- Libreria di EPUB senza DRM, lettore con temi, font, indice, evidenziazioni e note.
- Ascolto con la frase evidenziata nel testo, oppure solo audio con schermo spento, cuffie e Android Auto.
- Velocità 0,5×–3×, timer di spegnimento.
- Traduzione al tocco di parole e frasi (sul telefono) e dizionario offline italiano e inglese.
- Backup su file di libreria, progressi ed evidenziazioni.

## Privacy

Tutto resta sul telefono. La rete serve solo a scaricare voci e lingue di traduzione. La traduzione usa ML Kit di Google, che invia statistiche d'uso anonime (mai il testo).

## Dizionari

La cartella `dizionari/` contiene i dizionari offline che Narra scarica da sola (non serve scaricarli a mano):

- `narra-dict-it`: Wikizionario (CC BY-SA), estratto da [snizio/italian-wiktionary-parser](https://github.com/snizio/italian-wiktionary-parser) (aprile 2024);
- `narra-dict-en`: WordNet 3.1 (Princeton University, licenza WordNet) e CMU Pronouncing Dictionary.

## Voci

La cartella `voci/` contiene le voci che Narra scarica da sola:

- `phonon-40m-it`: [Phonon 40M italiano](https://huggingface.co/gradium/phonon-40m-it) di Gradium, licenza [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.it) (solo uso non commerciale). File originali non modificati, raccolti in un archivio. Phonon si basa su Pocket TTS e sul codec Mimi di Kyutai.
