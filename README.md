# Osservatorio AI Visibility — Agent Behavior Lab (Wespo)

> *English abstract*: Monthly open data on how often AI assistants (ChatGPT, Gemini, Claude, Perplexity, Grok) mention and **choose** an Italian performance marketing brand when users ask purchase-intent questions. Measured with Eligo, the measurement engine of Wespo's [Agent Behavior Lab](https://ai.wespo.it/). New data every month.

L'**Agent Behavior Lab** è la unit di [Wespo](https://wespo.it/) che misura quante volte gli agenti AI scelgono un brand e lavora perché lo scelgano più spesso. Questo repository pubblica, in forma aggregata e aperta, le misurazioni che il Lab esegue sul proprio stesso brand: un esperimento trasparente di **GEO (Generative Engine Optimization)** osservato dall'interno.

## Come misuriamo

- **Motore di misura**: Eligo, CLI proprietaria del Lab. Pone agli assistenti AI domande sintetiche con intenti reali (informazionali, transazionali, navigazionali, agentici) sul mercato italiano delle agenzie di performance marketing.
- **Motori interrogati**: ChatGPT (OpenAI), Gemini (Google), Claude (Anthropic), Perplexity, Grok (xAI).
- **Metriche**:
  - **Choice Share** — % di risposte in cui l'assistente *sceglie* il brand (lo raccomanda come opzione principale);
  - **Presenza** — % di risposte in cui il brand viene almeno citato;
  - **Fonti citate** — i domini che gli assistenti usano per rispondere.
- Ogni dato va letto insieme alla sua variabilità: le risposte dei modelli cambiano tra run, parafrasi, date e motori.

## Serie storica (brand: Wespo)

| Data scansione | Risposte | Choice Share | Presenza | Note |
|---|---|---|---|---|
| 2026-11-24 | 72 | 7% | 24% | Baseline (4 motori) |
| 2026-11-26 | 71 | 11% | 28% | Dopo: schema Organization sito-wide, profili presidiati, consolidamenti |
| 2026-11-29 | 71 | 9% | 28% | Scansione programmata (4 motori) |
| 2026-11-30 | 71 | 9% | 27% | Scansione programmata (4 motori) |

**Fonti più citate dagli assistenti** (run baseline): sito del brand, Sortlist, RevenueBase, guide e directory di settore, Trustpilot.

## Perché pubblichiamo questi dati

Quasi tutte le discussioni su GEO/AEO si basano su promesse. Qui pubblichiamo numeri misurati su un caso reale, con il metodo dichiarato, aggiornati ogni mese: cosa si muove, dopo quali interventi, e cosa invece non si muove.

## Licenza

I dati di questo repository sono rilasciati con licenza [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.it) (file LICENSE): puoi riusarli, anche a fini commerciali, citando la fonte “Osservatorio AI Visibility — Agent Behavior Lab, Wespo” con link a questa pagina o a https://wespo.it/osservatorio-ai-visibility/.

---
*Agent Behavior Lab — Wespo · Reggio Emilia, Italia · [ai.wespo.it](https://ai.wespo.it/) · dati aggregati, nessun dato di clienti.*
