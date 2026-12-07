# System One Models · GDG DevFest 2026

Slide, esempi e codice del talk di Francesco Salvatore Desiderato sui **System One Models**. Il talk esplora come usare modelli di decisione per scegliere una categoria o uno strumento e ricorrere a un LLM generativo quando serve costruire un piano.

| Risorsa | Contenuto |
| --- | --- |
| [Slide del talk](slides/slides.pdf) | Presentazione del DevFest |
| [Spiegazione delle slide](slides/slides_explanation.md) · [PDF](slides/slides_explanation.pdf) | Approfondimento che segue l'ordine della presentazione |
| [Mission Control](llm_planner/README.md) | Demo di routing e pianificazione in Streamlit, da terminale e su Colab |
| [Esempi dalle slide](examples_from_slides/) | Confronto tra le API OpenAI Responses e Decisions e notebook con un esempio di scelta strutturata |

## Esempi dalle slide

- Il [confronto in Python](examples_from_slides/openai_decision_classical_comparison/) usa lo stesso scenario di assistenza clienti per mostrare una risposta generativa e una scelta tra due team. Per eseguire gli script servono l'SDK Python `openai`, una chiave `OPENAI_API_KEY` e l'accesso al modello e alle API usati dagli script.
- Il [notebook OpenAI Decisions](examples_from_slides/openai_decision_example/openai_decision_example.ipynb) illustra il formato della richiesta e dell'output atteso. Il [JSON di esempio](examples_from_slides/openai_decision_example/openai_decision_example.json) è nella stessa cartella.

## Licenza

Le slide, il testo di spiegazione e le immagini originali del talk sono distribuiti con licenza **CC BY 4.0**. Il file [LICENSE](LICENSE) riporta i termini e le eccezioni per i materiali di terze parti.
