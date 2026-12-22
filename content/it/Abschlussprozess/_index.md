---
title: Processo di finalizzazione
slug: abschlussprozess
description: "Su questa pagina sono disponibili tutte le informazioni sul processo di finalizzazione della rilevazione dei dati dell’impresa ospedaliera, nonché sulle possibilità per interrompere o forzare un processo di finalizzazione."
weight: 75
type: docs
keywords: []
---

Istruzioni dettagliate: [Utente imprese](1_unternehmensuser.md), [Utente cantonale](2_kantonaluser.md) e [Utente UST](3_bfsuser.md).

## Svolgimento del processo di finalizzazione

{{<insertImage image="abschlussprozess-01.png" class="edge max-w-90">}}

## Interrompere il processo di finalizzazione

{{<insertImage image="abschlussprozess-abbrechen.png" class="edge max-w-90">}}

Per correggere eventuali errori nei dati, in rari casi può rendersi necessario interrompere il processo di finalizzazione per riattivare il caricamento. È possibile interrompere a qualsiasi livello, purché nessun utente del livello superiore lo abbia già portato a termine. Se un’impresa ospedaliera deve effettuare un nuovo caricamento, ma il Cantone ha già completato il processo, è possibile avvisare il Cantone tramite la chat dedicata alla rilevazione dei dati. Questa chat rimarrà infatti aperta anche durante il processo di finalizzazione. La possibilità di commentare i singoli casi viene invece disattivata non appena è avviato il processo di finalizzazione.

Un’eventuale interruzione a questo punto annulla l’intero processo di finalizzazione. Tutti i commenti già inseriti e le eventuali domande di benchmarking già compilate verranno tuttavia conservati.

## Forzare la finalizzazione

{{<insertImage image="abschluss-erzwingen.png" class="edge max-w-90">}}

Il fatto di forzare la finalizzazione deve rimanere un’eccezione e vi si deve fare ricorso solo nel caso in cui le persone responsabili non rispondano alle richieste di procedere autonomamente alla finalizzazione. I tre tipi di utente (utente statistico cantonale, utente amministrativo cantonale e superuser dell’UST) possono forzare la finalizzazione. Facendolo, il sistema imposta il livello sottostante su "Accettato" e lo finalizza secondo il processo descritto sopra.

La finalizzazione può essere avviata dall’utente dell’impresa ospedaliera solo dopo che l’impresa ha compilato tutti i campi obbligatori del questionario e solo una volta che il Cantone ha completato la verifica della plausibilità. A quel punto, nella colonna "Finalizzazione", lo stato dell’impresa passerà da "In sospeso" a "Pronto".

I rapporti di verifica vengono redatti e accettati per ciascun ospedale (BURGESV). Se un’impresa è composta da più ospedali, occorre che tutti i rapporti di verifica siano stati accettati prima che il processo di finalizzazione per l’intera impresa possa essere considerato concluso e, di conseguenza, si possa passare alla fase successiva (a livello cantonale o dell’UST).

I ruoli `SP_ErhV_Unternehmen`, `KT_ErhV(stat_Abschlussuser)`, `KT_Admin_Abschlussuser` e `BFS_Superuser` partecipano attivamente al processo di finalizzazione. Il `KT_Superuser` dispone solo di diritti di lettura.
