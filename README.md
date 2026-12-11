# virgilio-os1

Plugin per Claude che dà accesso alla documentazione ufficiale di **OS1** tramite **Virgilio**, il server MCP di **SCAO Informatica**.

## Cos'è OS1

**OS1** è un gestionale ERP prodotto da **Open Source Italia** (OSItalia) e distribuito tramite software house partner e rivenditori. Esiste in due versioni, **OS1** e **OS1 Enterprise**. Il manuale in linea descrive tutte le funzioni di OS1 Enterprise, e chi usa OS1 trova solo le finestre e le voci di menù previste dalla propria versione.

Attorno al gestionale ci sono moduli e software collegati, che la documentazione tratta in schede operative dedicate: OS1Box (Fatture, Intra, Ordini, Fiscale, Open Banking), OS1 CRM e l'integrazione con Arxivar.

## Cos'è Virgilio

**Virgilio** è il server MCP di SCAO Informatica che espone la documentazione di OS1 (manuale in linea e schede operative) con ricerca testuale. L'assistente la consulta, legge i documenti pertinenti e risponde citando la fonte. La documentazione è in italiano.

## Cosa fa il plugin

- Collega Claude al server MCP Virgilio.
- Include la skill `os1-docs`, che guida l'assistente: ricerca in italiano, lettura dei documenti, risposta con citazione della fonte, nessuna risposta a memoria.

## Come ottenere l'accesso

L'accesso a Virgilio non è libero: l'indirizzo email dell'utente deve essere **autorizzato**. Chiedi l'abilitazione al tuo referente commerciale SCAO Informatica, poi installa il plugin e accedi con quella stessa email quando il server lo richiede. Se la connessione viene rifiutata o non compaiono risultati, la causa più probabile è che l'email non sia ancora abilitata.

## Dati e privacy

Il plugin non contiene codice eseguibile: registra un server remoto e una skill di istruzioni.

- **Cosa viene inviato:** solo i parametri dei tool, cioè il testo delle ricerche, l'identificativo del documento da leggere e gli indirizzi degli screenshot da mostrare.
- **A chi:** esclusivamente al server di SCAO Informatica.
- **Cosa non viene inviato:** né la conversazione completa, né i file caricati, né la memoria o la cronologia di Claude.
- **Cosa viene restituito:** testi e immagini della documentazione di OS1, in sola lettura. Il plugin non modifica dati.

L'informativa sulla privacy è indicata nel campo apposito del manifest.

## Esempi di domande

- "Come si configura OS1BoxFatture?"
- "Cosa significa questo messaggio di errore in OS1?"
- "In quale tabella del database sono salvati i clienti?"
- "Come si importano i codici articolo in OS1?"

## Tool esposti dal server

- `search`: cerca nella documentazione (query in italiano)
- `fetch`: testo integrale di un documento
- `view_images`: mostra fino a 2 screenshot come immagini

## Chi siamo

**SCAO Informatica** sviluppa e mantiene Virgilio e questo plugin. Per segnalazioni e suggerimenti sulla documentazione di OS1 ci si rivolge al proprio rivenditore di fiducia.

## Licenza

MIT, vedi il file di licenza.
