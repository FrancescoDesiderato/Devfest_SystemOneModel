**System One Models — Spiegazione delle slide**

⚠️ Questo documento segue l'ordine delle slide.

**1\. System One e System Two**

Daniel Kahneman (*Pensieri lenti e veloci*) descrive due modalità di pensiero:

* **System One**: veloce, intuitivo, una "decisione" immediata.

* **System Two**: lento, deliberato, ragionato.

L'analogia guida il talk. Gli LLM generativi classici somigliano al System Two, perché ragionano e producono testo. I **System One Models** sono modelli che *leggono una decisione* in modo rapido, senza generare una risposta.

**2\. Scenario attuale**

**Come usiamo oggi gli LLM**

Negli **agenti AI**, per usare tool e orchestrare altri agenti si produce **testo strutturato**, ad esempio JSON. Esempi citati nelle slide:

* Pattern *Orchestrator-Worker* in LangGraph (LangChain).

* *Function calling* nelle API OpenAI.

In questi casi l'LLM spesso serve solo a **scegliere** qualcosa: quale tool chiamare, quale route seguire, quale categoria assegnare.

**Il limite: l'autoregressività**

Gli LLM sono in genere **autoregressivi**: generano **un token alla volta**, e ogni token dipende da quelli precedenti.

Esempio delle slide, con token \= parola e input *"Cosa hai perso diventando ingegnere ?"*:

1. Il modello prevede **solo il prossimo token**, qui "I".

2. Il token entra nell'input e il modello prevede il successivo, "capelli".

3. Si ripete finché la frase è completa.

Per generare una frase servono quindi molti passaggi sequenziali. Esistono ottimizzazioni che facilitano il processo, ma il limite di fondo resta.

**Punto chiave:** anche il testo strutturato (JSON per chiamare un tool) viene generato autoregressivamente, token per token, pur servendo solo a prendere una decisione. **È uno spreco di tempo e di costo.**

**3\. System One Models**

**Possibili output**

Un System One Model produce una decisione di un tipo definito in anticipo. Gli esempi di codice, tratti dalla documentazione "Decisions API" di OpenAI, mostrano tre tipi:

* **Choice**: scelta tra valori, ciascuno con una descrizione.

* **Livelli** (scala ordinale): ogni livello ha una descrizione.

* **Predicato**: una condizione vero/falso.

Negli esempi si definisce il tipo di output, si dà il contesto, e si indicano il modello e l'input. 

In generale queste sono le tipologie di output prodotte da questo tipo di modelli, di solito l’unica cosa che cambia tra i vari modelli è la denominazione di tali output.

**Come funzionano**

L'architettura di base è quella di un LLM. La modifica principale riguarda la **parte finale**.

Esempio:

* **Input**: *"È la terza volta che vi contatto. Il pagamento risulta doppio e sono veramente stufo."*

* **Caso Choice**, label: *Calmo, Molto Arrabbiato, Infastidito, Frustrato*.

Invece di generare testo, il modello esegue un **readout**.

**Il readout**

Sempre partendo dall’ultimo layer del Transformer, l.’operazione di readout è composta dai seguenti passaggi.

**1\. Seleziona i logits delle opzioni.** Dal vettore dei logits sull'intero vocabolario si prendono solo quattro token, A, B, C e D, che corrispondono alle etichette presenti nel prompt. A, B e C hanno logit 0, mentre D ha logit ln(27) ≈ 3,296. **Gli altri token non partecipano alla normalizzazione.**

**2\. Applica la softmax SOLO sui 4 token coinvolti.**

**3\. Ottieni una distribuzione.** Dopo la softmax ottengo le probabilità finali:

* A, Calmo: 3⅓%  
* B, Infastidito: 3⅓%  
* C, Frustrato: 3⅓%  
* D, Molto arrabbiato: 90%

Le probabilità sono non negative e sommano al 100%.

**Perché farlo?** Si legge una decisione invece di generare una risposta. Basta un solo forward pass, senza decoding token per token. 

Fonte: [https\://arxiv.org/abs/2610.15501v1](https://arxiv.org/abs/2610.15501v1)  

**Calibrazione delle decisioni**

Calibrare significa far sì che le probabilità del modello **rispecchi le vere probabilità** delle opzioni. Se il modello dà il 70% a una label, quella label dovrebbe essere corretta circa il 70% delle volte. Questo rende la confidenza utilizzabile, ad esempio per soglie o per passare il caso a un LLM più potente. Per addestrare i system one models, infatti, si utilizza il metodo RLCD che ha proprio questo obiettivo.

**4\. È un normale classificatore?**

Non solo. È **molto più di un classificatore** grazie alla capacità di **generalizzare**: le label sono descritte in linguaggio naturale, quindi si possono cambiare o aggiungere senza riaddestrare da zero.

Attenzione a due limiti:

* ⚠️ Funziona solo se le label hanno **un significato comune**, cioè un senso condiviso nel linguaggio. Etichette arbitrarie o interne ("classe\_7") non funzionano.

* ⚠️ Alla base c'è comunque un LLM, quindi ne eredita limiti e bias. \[Per esempio non è adatto come classificatore tabellare\]

**5\. Conviene rispetto ai classici LLM?**

Confronto su velocità e costi, con dati dalle slide.

| Fonte / modello | Tempo di risposta | Costo |
| :---- | :---- | :---- |
| JEV (TypeSafe AI) | 70–500 ms | Input \$0.042/MTok, output gratis |
| LLM generici | 3–329 s | Input da \$0.20 a \$10/MTok, output circa 5× più caro dell'input |

| Fonte / modello | Tempo di risposta | Costo |
| :---- | :---- | :---- |
| Decision gpt6Luna (routing di un ticket) | 178 ms | Input \$0.10/1M token, output gratis |
| OpenAI gpt6Luna (routing di un ticket) | 3.1 s | Input \$0.10/1M, output \$0.50/1M |

Il vantaggio viene dal fatto che l'output è letto dalle probabilità e non generato, quindi **non si pagano token di output** e la latenza crolla di uno o due ordini di grandezza. Nel routing di un ticket la differenza è circa 178 ms contro 3.1 s.

**6\. Dove il System One non basta**

Gli **LLM classici servono ancora**. Il System One è ideale per decisioni chiuse come classificare, instradare, filtrare o valutare un predicato. Restano all'LLM generativo:

* Generazione di testo libero.

* Ragionamento articolato (System Two).

* Compiti aperti che non si riducono a una scelta tra opzioni.

L'architettura pratica è quindi la **co-esistenza**: un System One veloce ed economico per decidere, un LLM generale per le parti che richiedono generazione o ragionamento.

**7\. Messaggi da portare a casa**

1. Gli LLM generano un token alla volta, anche quando serve solo una decisione.

2. I System One Models leggono la decisione dalle probabilità dell'ultimo token (**readout**) in un solo forward pass.

3. Con la **calibrazione** le probabilità sono affidabili.

4. Sono più veloci ed economici degli LLM generici e generalizzano meglio dei classificatori tradizionali, ma solo con label semanticamente significative.

5. Non sostituiscono gli LLM classici: i due tipi di modello si **completano**.