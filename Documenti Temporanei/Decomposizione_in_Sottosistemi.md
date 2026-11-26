# *Decomposizione in sottosistemi*

Il sistema è decomposto in **sette sottosistemi** organizzati in un'architettura chiusa a **tre livelli**: Presentazione, Logica Applicativa e Gestione Dati e Servizi. Ogni livello utilizza soltanto i servizi del livello immediatamente inferiore e non ha conoscenza dei livelli superiori. Ogni sottosistema espone i propri servizi attraverso un unico oggetto interfaccia, realizzato con il pattern Facade.

Nel livello di Logica Applicativa i sottosistemi sono partizioni indipendenti: nessuno dipende da un altro, quindi nessun oggetto control invia messaggi a un control di un altro sottosistema. Ogni control comunica soltanto con i boundary del livello di Presentazione e con i servizi del livello di Gestione Dati e Servizi. Quando due casi d'uso operano sugli stessi dati, come la modifica di un corso e le prenotazioni delle sue lezioni, il punto di incontro è GestioneDati, secondo lo stile architetturale a repository.

![Diagramma dei sottosistemi](Diagramma_Sottosistemi.png)

## Livello di Presentazione

| Sottosistema | Descrizione |
|---|---|
| InterfacciaUtente | Contiene tutti gli oggetti boundary, cioè le schermate dei mock-up del RAD, organizzate nelle aree del sito: area pubblica, area utente, area segreteria, area infermeria, area professionale del responsabile e area manager. Inoltra le richieste dell'attore al sottosistema applicativo competente e ne mostra i risultati. |

## Livello Logica Applicativa

| Sottosistema | Descrizione | Oggetti control | Casi d'uso |
|---|---|---|---|
| GestioneUtenti | Gestisce gli utenti e i loro dati: registrazione, autenticazione, profilo e collegamento a Google Calendar, anagrafica dei clienti gestita dalla segreteria, controllo delle radiazioni e stato di salute aggiornato dal medico. | Registrazione_Control, Autenticazione_Control, Profilo_Control, GestioneClienti_Control, StatoSalute_Control | UC 1, UC 1.1, UC 2, UC 2.1, UC 6, UC 8, UC 8.1, UC 11 |
| GestioneCorsi | Gestisce il catalogo, l'inserimento e la modifica dei corsi con le relative lezioni e variazioni, e il monitoraggio dei corsi da parte del responsabile. | Catalogo_Control, GestioneCorsi_Control, MonitoraggioCorsi_Control | UC 1 (catalogo), UC 12, UC 13, UC 13.1 |
| GestionePrenotazioni | Gestisce l'agenda degli utenti: le prenotazioni degli allenamenti (fatte dall'utente o dalla segreteria per suo conto) e le visite mediche (prenotate dall'utente o registrate dal medico). Lezioni e visite stanno nello stesso sottosistema perché condividono il vincolo per cui un utente non può avere due impegni nella stessa fascia oraria. | Prenotazione_Control, VisitaMedica_Control | UC 3, UC 3.1, UC 3.2, UC 4, UC 5, UC 9, UC 10, UC 10.1 |
| GestioneTicket | Gestisce l'invio dei ticket e la loro lavorazione da parte della segreteria (1° livello) e del manager (2° livello). | InvioTicket_Control, GestioneTicket_Control | UC 7, UC 7.1, UC 14 |

## Livello Gestione Dati e Servizi

| Sottosistema | Descrizione |
|---|---|
| GestioneDati | Contiene gli oggetti entity e ne gestisce la persistenza sul DBMS: Visitatore, Utente, Dipendente e relativi ruoli, Radiazione, Operazione, Corso, Lezione, Iscrizione, VariazioneCorso, Prenotazione, VisitaMedica, Ticket, Nota. Offre anche le verifiche usate da più sottosistemi applicativi: posti liberi di una lezione, fascia oraria libera dell'utente (lezioni e visite insieme), e-mail già registrata e persona radiata. Applica le transazioni descritte nella gestione delle concorrenze. |
| ServiziEsterni | Incapsula la comunicazione con i sistemi esterni tramite adattatori: l'invio di e-mail e notifiche attraverso il server di posta e la sincronizzazione degli eventi con Google Calendar. |

Le notifiche sono un servizio di questo livello e non un oggetto control, perché non realizzano un caso d'uso e non hanno oggetti boundary. In questo modo l'invio di un'e-mail non richiede messaggi tra control.

## Dipendenze tra sottosistemi

| Sottosistema | Dipende da |
|---|---|
| InterfacciaUtente | GestioneUtenti, GestioneCorsi, GestionePrenotazioni, GestioneTicket |
| GestioneUtenti | GestioneDati, ServiziEsterni |
| GestioneCorsi | GestioneDati, ServiziEsterni |
| GestionePrenotazioni | GestioneDati, ServiziEsterni |
| GestioneTicket | GestioneDati, ServiziEsterni |
| GestioneDati | DBMS (sistema esterno) |
| ServiziEsterni | Server SMTP, Google Calendar (sistemi esterni) |

## Criteri adottati

- **Numero di sottosistemi e di livelli**: sette sottosistemi su tre livelli, nel limite di 7±2 sottosistemi e con 3 livelli come consigliato dall'euristica di decomposizione.
- **Alta coesione**: ogni sottosistema applicativo raggruppa i control di una stessa area funzionale, che lavorano sugli stessi oggetti entity.
- **Basso accoppiamento**: le partizioni del livello applicativo non dipendono tra loro e l'architettura è chiusa, quindi una modifica a un sottosistema applicativo non ha impatto sugli altri.
- **Tracciabilità**: ogni sottosistema applicativo è riconducibile a un insieme di casi d'uso e ogni caso d'uso è assegnato a un oggetto control.
