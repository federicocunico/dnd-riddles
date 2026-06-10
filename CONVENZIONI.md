# Convenzioni dell'Archivio

Questo file definisce **come è strutturato l'archivio**: la scala di difficoltà,
lo schema delle voci, gli ID e i tag. Serve sia al DM (per leggere) sia a chi
aggiunge nuove voci (per restare coerente).

Torna all'[indice generale](INDEX.md).

---

## 1. Scala di difficoltà / fasce di livello

Le voci sono divise in **4 fasce**, mappate orientativamente ai tier di D&D 5e.

| Fascia | Livelli D&D | Etichetta | A chi è adatta |
|:------:|:-----------:|-----------|----------------|
| **1**  | 1-4   | Facile  | Tavoli nuovi, enigmi rapidi, soluzioni intuitive |
| **2**  | 5-10  | Medio   | Richiede ragionamento, qualche passaggio logico |
| **3**  | 11-16 | Difficile | Più livelli di deduzione, indizi sparsi, ostacoli |
| **4**  | 17-20 | Epico   | Rompicapi complessi, multi-fase, alta posta in gioco |

> **Importante:** per gli **indovinelli** la fascia misura la difficoltà del
> rompicapo per i **giocatori** (le persone al tavolo), non il livello dei
> personaggi. La mappatura ai livelli D&D è solo una guida: un indovinello
> "Facile" può comparire benissimo in un'avventura di alto livello come momento
> di respiro. Per le **sfide** la fascia tiene conto anche della posta in gioco
> narrativa e della complessità degli ostacoli.

---

## 2. Tipo di voce

- **Indovinello** — un rompicapo verbale/logico: si pone una domanda o un testo
  enigmatico, i giocatori rispondono con una parola o un concetto.
- **Sfida** — una situazione/ambiente da risolvere con azioni: stanze-trappola,
  meccanismi, sequenze, prove sociali, puzzle ambientali. System-agnostic:
  niente statistiche, solo descrizione e logica adattabili a qualsiasi GDR.

### Sottotipi (tag)
- `logico` — deduzione pura, conoscenza comune.
- `laterale` — pensiero laterale, la risposta è "ovvia" solo a posteriori.
- `ambientale` — si risolve interagendo con l'ambiente/oggetti.
- `sociale` — negoziazione, inganno, persuasione, lettura di un personaggio.
- `parole-ITA` — gioco di parole **che funziona in italiano** (originale o
  adattato; se tradotto, l'adattamento è segnalato in *Origine*).
- `matematico` — conteggi, sequenze numeriche, logica formale.

---

## 3. Schema di una voce

Ogni voce, dentro il file tematico, segue **esattamente** questo schema:

```markdown
### [TEMA-TIPO-NNN] Titolo  {#tema-tipo-nnn}
**Tipo:** Indovinello — **Fascia:** 2 · Liv. 5-10 (Medio) — **Tema:** Pirati
**Sottotipo:** logico

**Narrazione (da leggere ai giocatori):**
> Testo evocativo in italiano, pronto da leggere ad alta voce al tavolo.

**Soluzione:** la risposta, con eventuale spiegazione del perché.

**Indizi (progressivi):**
1. Indizio vago, da dare se i giocatori sono bloccati.
2. Indizio più diretto.
3. Indizio quasi esplicito (ultima spiaggia).

**Note per il DM / adattamento:** _(opzionale)_ varianti, come incastrarla nel
dungeon, cosa succede se sbagliano, come scalare la difficoltà.

**Origine:** fonte e lingua originale; se tradotto/adattato, perché la resa
regge in italiano.
```

Campi **obbligatori**: intestazione con ID + ancora, riga meta (Tipo/Fascia/Tema),
Narrazione, Soluzione, almeno **2 indizi**. *Note* e *Origine* sono consigliati.

---

## 4. Schema degli ID

Formato: **`TEMA-TIPO-NNN`**

- **TEMA** (3 lettere):

  | Codice | Tematica | File |
  |:------:|----------|------|
  | `PIR` | Pirati / mare | [pirati.md](pirati.md) |
  | `MOS` | Mostri / bestie | [mostri.md](mostri.md) |
  | `TOR` | Torri & zone magiche | [torri-magiche.md](torri-magiche.md) |
  | `DUN` | Dungeon generale | [dungeon-generale.md](dungeon-generale.md) |
  | `LUO` | Luoghi chiusi (case, ville, manieri) | [luoghi-chiusi.md](luoghi-chiusi.md) |
  | `GRO` | Grotte & sotterranei | [grotte-sotterranei.md](grotte-sotterranei.md) |
  | `NAT` | Natura & foreste | _natura-foresta.md (riservato, non ancora creato)_ |
  | `INF` | Inferi & piani elementali | _inferi-elementi.md (riservato, non ancora creato)_ |

- **TIPO** (1 lettera): `I` = Indovinello, `S` = Sfida.
- **NNN**: numero progressivo a 3 cifre, **indipendente per tema+tipo**
  (es. `PIR-I-001`, `PIR-I-002`, `PIR-S-001`).

L'**ancora** markdown è l'ID in minuscolo: `{#pir-i-001}`. Così l'indice può
linkare la singola voce con `pirati.md#pir-i-001`.

---

## 5. Come usare l'archivio al tavolo

1. Parti dall'[INDEX](INDEX.md): scegli per **tematica**, **livello** o **tipo**.
2. Apri la voce: leggi ai giocatori **solo** il blocco *Narrazione*.
3. Tieni *Soluzione*, *Indizi* e *Note* per te.
4. Se si bloccano, rilascia gli indizi **uno alla volta**, dal più vago.
5. Adatta nomi/luoghi al tuo mondo: tutto è system-agnostic.

---

## 6. Aggiungere una nuova voce (checklist)

- [ ] Assegna il prossimo ID libero per quel tema+tipo.
- [ ] Inseriscila nella fascia giusta, sotto la sezione Indovinelli o Sfide.
- [ ] Compila tutti i campi obbligatori (min. 2 indizi).
- [ ] Aggiungi la riga corrispondente nella tabella maestra di [INDEX.md](INDEX.md).
- [ ] Verifica che l'ancora sia unica e che il link dall'indice funzioni.
