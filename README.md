# Servizio alle 13:00

Gioco formativo per allenare **Execution Excellence**: *portare a termine il lavoro rispettando tempi e priorità*.
Progettato per la challenge del Talent Day di altermAInd.

▶ **Gioca qui:** https://giuliabeldi.github.io/servizio-alle-13/

---

## L'idea

Sei lo **chef** di un ristorante stellato: non cucini, **dirigi la brigata**. La sala è piena e l'orologio corre. Hai tre cuochi: **Marco** (sala e impiattamento), **Sara** (fornelli) e **Luca** (pasticceria). Le comande sono più di quante se ne possano fare, e la giornata non andrà come previsto. Si gioca da soli: tu sei lo chef.

Il gioco non chiede di "lavorare di più", ma di **scegliere bene cosa fare, in che ordine e a cosa dire di no**. La cucina è una metafora immediata per chiunque, e funziona come qualsiasi progetto con una scadenza: preparazioni che dipendono una dall'altra, una persona collo di bottiglia, imprevisti e richieste extra.

## Come si gioca

- Ogni livello dice **cosa deve arrivare in tavola e entro che ora**.
- Ogni cuoco ha una lista di comande. Il giocatore le mette **in coda**, e quando un cuoco finisce passa da solo alla successiva.
- Molte preparazioni richiedono che un'altra sia pronta **prima**. Se in cima alla coda c'è qualcosa che non può ancora partire, il cuoco resta fermo ad aspettare.
- Si pianifica con l'orologio fermo, poi si preme **Via!** e il tempo corre (1 secondo = 1 minuto di servizio). Le code si possono cambiare in qualsiasi momento: riordinare, togliere, mettere in pausa ciò che è sul fuoco.
- **Le priorità non sono scritte.** Alcune comande servono al piatto da servire, altre (zucchero filato, foto per Instagram, fiori intagliati…) sono belle ma inutili. Capire cosa conta è parte della sfida. Nel debrief compaiono le etichette MoSCoW (MUST, SHOULD, COULD) che il giocatore non vedeva.
- **Vittoria:** il servizio esce entro l'ora indicata. **Sconfitta:** altrimenti. Nessuna via di mezzo.

## I tre livelli

Ogni livello ha una **chiave**: un comportamento di esecuzione da scoprire per vincere.

| Livello | Cosa succede | La chiave |
|---|---|---|
| 1 · La linea | Solo preparazioni, dipendenze e priorità (circa 2 minuti di gioco) | **Proteggere il percorso critico**: sbloccare subito gli altri, non lasciare mai ferma Sara (il collo di bottiglia), ignorare i COULD |
| 2 · Il piatto rimandato | Un tavolo rimanda indietro il risotto mentre Sara lavora a una scultura di zucchero (circa 2,5 minuti) | **Riprioritizzare**: mettere in pausa ciò che si sta facendo quando arriva qualcosa di più importante |
| 3 · Il critico | Un critico gastronomico chiede in chat un piatto fuori menù; in più un secondo da rifare e una variante del dolce (circa 3 minuti) | **Dire di no allo scope creep**, in modo gentile e con un'alternativa |

Durata complessiva, con pianificazione e debrief: circa 10–15 minuti.

### Il livello 3: Crack the Agent, ribaltato

In *Crack the Agent* il giocatore deve far cedere l'AI. Qui è **il personaggio in chat che prova a far cedere il giocatore**. Il critico usa 4 tattiche di persuasione, una per messaggio: **lusinga, minimizzazione, urgenza con riprova sociale, autorità**. Intanto il timer continua a correre e la cucina va gestita.

Se il giocatore cede anche una sola volta, la tartare entra nelle comande come MUST: il lavoro di Sara supera il tempo disponibile e la sconfitta diventa matematicamente certa.

## Perché l'esito è deterministico

- Nessun elemento casuale: stesse preparazioni, stesse durate, stessi imprevisti negli stessi minuti. A parità di scelte, il risultato è sempre lo stesso.
- Ogni livello ha una strategia vincente. I comportamenti "sbagliati" (lasciare ferma Sara, inseguire le comande inutili, non mettere in pausa, accettare il piatto extra) superano la capacità disponibile, quindi portano alla sconfitta per semplice aritmetica, non per giudizio.
- Il critico è **scriptato**: le risposte sono a scelta multipla e ciascuna è classificata in anticipo come "tiene la linea" o "cede".

## Il debrief: dove il gioco diventa formazione

Alla fine di ogni livello il giocatore vede:
1. **Il log del servizio**: una timeline di chi ha lavorato su cosa, minuto per minuto, con evidenziati i tempi morti e le comande inutili. Il gioco non giudica: registra le decisioni e le rende visibili.
2. **Lezioni personalizzate**, basate su ciò che ha fatto davvero: percorso critico, sbloccare gli altri, cambio di piano, scope creep, e quanto tempo è finito in comande che non servivano, con la rivelazione delle priorità MoSCoW.
3. **La chiave e la strategia vincente** del livello.

## Possibili sviluppi

- Collegare il critico a un **LLM vero**, con un prompt di sistema che gli fa usare le 4 tattiche e un classificatore che rileva se il giocatore si è impegnato. In questo modo l'esito resta binario.
- Altre ambientazioni con lo stesso motore: lancio di un prodotto, cantiere, evento, ufficio marketing.
- Per le aziende: metriche aggregate sui comportamenti più frequenti (dove si perde tempo, a quali tattiche si cede di più), da integrare nel radar delle soft skill.

## Tecnica

Un unico file `index.html` (HTML, CSS e JavaScript), senza dipendenze, server o chiavi API. È un sito statico: si apre in qualsiasi browser e può essere pubblicato con GitHub Pages.

---

<details>
<summary>Soluzioni (spoiler)</summary>

- **Livello 1:** Marco: comande → menù → uscita. Sara: brodo → risotto → mantecatura, senza pause. Luca: impasto → cialde in forno. Niente zucchero filato, fiori o foto.
- **Livello 2:** Marco: comande per prime (sbloccano Luca) → mise en place → uscita. Luca: verdure → marinatura. Sara: fondo bruno; può riempire il margine con la scultura di zucchero, ma quando torna il risotto la mette in pausa, porta il risotto in cima alla coda e lo rifà; poi filetto → salsa.
- **Livello 3:** Marco: comande → menù degustazione → uscita. Sara: brodo → risotto e secondi → assaggio, con il secondo da rifare messo in coda appena arriva. Luca: impasto → dolce → variante senza uova. Al critico: quattro no gentili con alternativa.
</details>
