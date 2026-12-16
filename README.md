# FiscalBot Gap Scan per Claude

Il Gap Scan anonimo di [FiscalBot](https://fiscal.bot) fa sette domande chiuse:
- tipo di lavoro;
- fasce d'età dei figli;
- affitto;
- mutuo per la casa in cui si abita;
- lavori edilizi;
- fondo pensione;
- polizze vita o infortuni.

Con le risposte restituisce l'elenco delle voci della dichiarazione dei redditi da verificare con il proprio
commercialista o CAF e delle scelte da valutare entro il 31 dicembre. Ogni voce riporta la sua norma e
la vigenza. Limiti e percentuali vengono da un registro di regole fisse, non dal modello.

Non è consulenza fiscale. Il plugin non calcola imposte o rimborsi e non compila, firma o invia il 730.

## Che cosa contiene e che cosa invia

- `skills/gap-scan/SKILL.md`: le istruzioni per Claude (quali domande fare, come mostrare il risultato,
  cosa non fare).
- `.mcp.json`: un solo connettore MCP remoto, `https://mcp.fiscal.bot/mcp`, senza autenticazione.

Al server arrivano **solo le sette risposte chiuse**, scelte da elenchi fissi. Il server rifiuta qualsiasi
altro campo: niente nomi, codici fiscali, indirizzi, date, importi, dati sanitari o documenti.
Le risposte non vengono salvate né scritte nei log. Il plugin non legge file, non esegue comandi e non
contatta altri indirizzi.

## Installazione in Claude Code

```
/plugin marketplace add lisarigroup/fiscalbot-plugins
/plugin install fiscalbot-gap-scan@fiscalbot
```

## Privacy, termini e supporto

- Informativa privacy: https://fiscal.bot/plugin/privacy
- Termini d'uso: https://fiscal.bot/plugin/termini
- Supporto: support@fiscal.bot

Editore: Mediaverse Technology S.r.l. ICC, Corso di Porta Romana 6, 20122 Milano, P. IVA 12630450968.
