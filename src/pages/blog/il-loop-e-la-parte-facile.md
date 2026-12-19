---
layout: ../../layouts/_partials/RetroBlogPostLayout.astro
title: Il loop è la parte facile
author: Michael Di Prisco
description: Un agente è solo un loop. Un agente fatto bene no, e ne ho costruito uno per vedere quanto sono distanti.
date: 2026-12-20
AISupport: mid
lang: it
hasTranslation: true
customTranslationUrl: /blog/en/the-loop-is-the-easy-part
---

## Disclaimer.

> Da anni scrivo i miei articoli prima in inglese e solo dopo li traduco in italiano. Di conseguenza reputo la versione inglese di questo articolo molto più chiara e comprensibile e suggerisco a chi si senta a proprio agio con la lingua di leggerlo nella lingua nella quale è stato redatto [qui](https://cadienvan.github.io/blog/en/the-loop-is-the-easy-part).

## Introduzione

*Prima di tutto: mikrobo, il piccolo harness di cui parla questo post, ora è open source. Il link è alla fine, subito dopo la parte in cui spiego perché non dovresti usarlo.*

A dicembre, durante uno dei nostri momenti di formazione in Jointly, qualcuno ha fatto una domanda a cui nessuno di noi sapeva rispondere come si deve: cosa c'è davvero sotto Claude Code? Lo usiamo ogni giorno e abbiamo tutti un'opinione sui suoi sbalzi d'umore, ma nessuno in quella stanza aveva mai guardato sotto il cofano, soprattutto perché non c'è nessun cofano da alzare. Così abbiamo fatto la cosa più vicina: abbiamo costruito una macchinina.

Ci è voluta mezz'ora e qualche collega. L'SDK JavaScript di Ollama, un modello con circa due miliardi di parametri effettivi che girava su un portatile, un loop che mandava la conversazione al modello ed eseguiva qualunque tool richiedesse, e un solo tool, che restituiva una data. Abbiamo chiesto al modello qualcosa su una data, il modello ha chiamato il nostro tool, il tool ha risposto e il modello ci ha detto il risultato. Un agente completo, nel tempo di una pausa pranzo.

È il momento a cui arriva prima o poi chiunque ne costruisca uno, quello in cui dici "ah, quindi un agente è solo un loop". È vero, e ho il commit a dimostrarlo. È anche la cosa vera meno utile che ho imparato questo mese, perché un agente è un loop nello stesso modo in cui un'auto è un motore con una sedia avvitata sopra. Un agente fatto bene non è affatto un loop, e il resto di questo post parla della distanza tra le due cose.

## L'altroieri

Scrivere anche solo questo a mano mi ha mostrato quante cose davo per scontate. Il modello non sa che giorno è, e la descrizione del tool deve dirlo esplicitamente, altrimenti tira a indovinare. "Oggi" dipende da un fuso orario, quindi il tool ne deve scegliere uno. Poi è arrivata la domanda che mi ha bloccato: che giorno era l'altroieri? È oggi meno due giorni, un calcolo stupidissimo, eppure ho faticato a decidere come strutturarlo. Deve capire la frase il tool, o il modello? Ho chiesto a Claude di aiutarmi a ragionarci, e la risposta è la forma che il tool ha ancora oggi: il modello trasforma le parole in un numero, il tool si limita ad aggiungere quel numero di giorni a oggi. Un solo parametro intero, `days_offset`, e una descrizione con degli esempi (-1 per ieri, -7 per una settimana fa) che insegna al modello come compilarlo.

Il loop, la parte che tutti chiamano facile, dopo mezz'ora aveva già i suoi dettagli. Un limite di dodici passi consecutivi (poi alzato a 25), perché i modelli piccoli a volte si incastrano e chiamano i tool in tondo. Gli errori restituiti al modello come risultato del tool invece di fermare il programma, così il modello può leggerli e correggersi. Una temperatura bassa, perché con quella le chiamate ai tool sono molto più precise. Niente di tutto questo è difficile, ma bisogna saperlo, e questo era un tool che restituiva una data.

## Molto lontano

A quel punto avevo capito cosa c'era sotto il cofano, e la domanda più interessante era un'altra: quanto è distante un agente da un loop? La risposta è molto, e l'ho scoperto provando ad accorciare la distanza.

Da solo non potevo farcela. Ho due figli piccoli, il mio tempo libero arriva a fette di quaranta minuti dopo che si sono addormentati, sempre che si addormentino, e nessuno scrive un harness a fette di quaranta minuti. Così, dopo aver esplorato i primi tool a mano, sono passato al modo in cui lavoro ogni giorno: coordinare Claude Code invece di scrivere io. Da lì ha scritto lui la maggior parte del codice e io ho tenuto le decisioni. Ogni funzionalità più grande partiva da un piano, un file con la mia richiesta copiata alla lettera, le domande che Claude mi faceva prima di cominciare, le mie risposte, i passi e, alla fine, cosa era stato davvero costruito e le decisioni prese per strada.

Le domande sono state la parte da cui ho imparato di più. Quando ho chiesto un comando `/schedule` che accettasse intervalli come `5m` e `2m`, Claude mi ha chiesto come dovesse distinguere cinque minuti da due mesi. Non avevo visto la collisione. La risposta, `mo` per i mesi, è scritta nel piano. Altre volte proponeva un default, per esempio tenere i server MCP spenti finché non li accendo io, e lo accettavo dopo aver letto il perché. Per me lavorare con un agente su una codebase vera è andata così: le decisioni sono rimaste mie, e lui continuava a trovare quelle che non sapevo di dover prendere.

## Tutto quello che sta intorno al loop

La prima differenza reale tra un agente e un loop salta fuori quando gli dai una shell. Un loop con un tool che restituisce una data non può fare danni. Un loop con `bash` sì, e non solo perché il modello sbaglia: legge file e pagine web, e ognuno di essi può contenere istruzioni che sembrano arrivare da me.

La sandbox è stata il mio contributo, e l'unica parte in cui mi sono documentato prima di chiedere aiuto. Ho guardato cosa offre macOS e mi sono fermato su Seatbelt, il meccanismo dietro `sandbox-exec`. Apple segna il comando come deprecato, ma il meccanismo sottostante è vivo, e lo usa anche Codex di OpenAI. Poi ho chiesto a Claude Code di aiutarmi a implementarlo, e ogni regola è finita con una ragione dietro. I comandi possono scrivere solo nel workspace, nella cartella temporanea e nella cache di npm. Non possono leggere le cartelle di credenziali come `.ssh` o `.aws`, il portachiavi, i dati dei browser o i file `.env`. Non possono raggiungere i servizi di sistema che aprono altre app o leggono gli appunti. La rete è spenta finché non la accendo io, e il comando parte con un ambiente minimo, così nessuna chiave API o token della mia shell arriva fino a lui. Anche Linux ha i suoi strumenti per questo, bubblewrap per esempio, ma quella parte non l'ho fatta: lì l'esecuzione è disabilitata invece di girare senza protezione.

I buchi che non avevo visto sono un'altra storia, e li ha trovati Claude Code. Il primo era dentro la mia stessa sandbox: il workspace era scrivibile, `.git` compreso, e un hook lasciato in `.git/hooks` sarebbe stato eseguito dopo, fuori dalla sandbox, la prossima volta che uso git. Ora `.git/hooks` e `.git/config` sono off limits, e non scommetterei che quei due percorsi chiudano ogni strada per aggirarla. Il secondo era nei tool di git. Leggono soltanto, quindi li avevo considerati sicuri. Non lo sono: un repository può portarsi dietro un `.git/config` con impostazioni che indicano a git dei programmi da eseguire, come `core.fsmonitor`, che git lancia ogni volta che aggiorna il suo indice, quindi un `git status` o un `git diff` di sola lettura su un repository ostile può eseguire comandi. Ora i tool chiamano git senza shell, con opzioni che spengono i meccanismi che conosco, e un test apposito usa una configurazione ostile per dimostrarlo. Curiosamente, mentre scrivevo questo articolo ho letto online che lo stesso trucco, tramite `core.fsmonitor`, aveva funzionato contro Claude Code stesso e contro diversi altri agenti di coding, in una classe di vulnerabilità che i ricercatori hanno chiamato [GitSpawn](https://labs.cloudsecurityalliance.org/research/csa-research-note-gitspawn-ai-coding-agent-rce-20260903-csa/). Claude Code ha corretto quel percorso nella versione 2.1.196. Il terzo buco era nell'interfaccia. La pagina ascolta solo su `127.0.0.1`, e pensavo bastasse. Non basta, per via del DNS rebinding: un sito aperto nel browser può far puntare il proprio dominio a `127.0.0.1` e mandare richieste alla pagina che approva i comandi. Ora la pagina controlla l'header `Host` e richiede un token casuale, generato a ogni avvio, su ogni chiamata.

È la parte dell'esperimento a cui penso di più. L'agente che mi aiutava a costruire un agente vedeva i modi in cui un agente viene attaccato meglio di me.

## La voce conta ancora

Ho eseguito tutto quello che ho descritto su quello stesso modello piccolo, su un portatile, e funziona. Ha costruito una piccola libreria JavaScript con funzioni semplici. Non l'ho provato su niente di più complesso, e non trarrei conclusioni oltre questo.

Il limite vero è il contesto. Un modello piccolo ha poco spazio e perde il filo in fretta, e questo ha plasmato l'harness più di qualunque funzionalità. I server MCP partono disattivati, perché un solo server può riempire il prompt di descrizioni di tool che il modello non ha bisogno di conoscere. I file di regole sono limitati a 8.000 caratteri ciascuno e 20.000 in totale. L'output dei comandi viene tagliato a 20.000 caratteri. Una buona parte del codice esiste per tenere le informazioni lontane dal modello, non per dargliene di più.

È [Harness is King](https://cadienvan.github.io/blog/harness-is-king/) visto dall'altra parte. Lì scrivevo che il modello fissa il tetto e l'harness decide quanto ne raggiungi. Costruendone uno, ho visto che con un modello piccolo l'harness deve portare con sé buona parte dell'intelligenza: descrizioni precise, esempi, limiti e controlli dentro ogni tool. Sono convinto che con un modello allo stato dell'arte potrei dargli tool molto più complessi con molto meno codice scritto al loro interno. Il modello non è tutto lo spettacolo, ma ne è una parte importante.

## Il minimo

Voglio essere preciso su cosa ho costruito. mikrobo garantisce il minimo e nient'altro: finché i suoi comandi restano nella sandbox, l'agente non si metterà, per nessun motivo, a formattarmi il disco. Sono sicuro che il lavoro non è finito, perché ogni volta che ho guardato da vicino una parte, da solo o con Claude Code, è uscito qualcosa di nuovo. Non lo userei in produzione. È un esperimento, e lo racconto per quello che mi ha insegnato, non per lo strumento in sé.

Quello che mi ha insegnato è la dimensione della distanza tra il loop che abbiamo scritto in mezz'ora e gli strumenti che uso ogni giorno. Claude Code e gli strumenti come lui sembrano un modello collegato a un terminale, e dietro c'è un lungo e complicato processo di ingegneria fatto di domande come quelle in cui mi sono imbattuto in pochi giorni: cosa succede se il repository è ostile, se una pagina web è ostile, se il modello si confonde, se l'utente approva senza leggere. Diamo tutto questo per scontato. Anch'io lo facevo, finché non ho provato a costruirne un piccolo pezzo.

## mikrobo è open source

mikrobo ora è open source, con licenza MIT: [github.com/cadienvan/mikrobo](https://github.com/cadienvan/mikrobo). Parla con Ollama e con qualunque server compatibile con OpenAI o Anthropic, solo attraverso la sua pagina web, ed esegue comandi solo su macOS, dove è disponibile la sandbox Seatbelt. È un progetto di studio alla versione 0.1, e tale resterà.

Se lo apri, ti consiglio di partire da `MIKROBO.md` più che dal codice. Contiene le regole che ogni agente segue quando lavora sul repository, da come verificare che i test possano davvero fallire a cosa non deve mai comparire in un log, e racconta come è stato costruito meglio di quanto faccia il codice.

E se ti ha aiutato a vedere cosa c'è sotto gli strumenti che usi ogni giorno, lasciagli una stella.
