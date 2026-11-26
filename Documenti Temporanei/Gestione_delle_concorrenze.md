# *Gestione delle concorrenze*

Vi sono diverse operazioni che coinvolgono risorse condivise che il sistema deve gestire, per evitare incoerenze tra i vari dati.
In particolare, durante la prenotazione delle lezioni, più utenti potrebbero tentare contemporaneamente di occupare l'ultimo posto disponibile. È quindi necessario garantire il rispetto della capienza massima di ciascuna lezione, evitando assegnazioni multiple dello stesso posto.

Un ulteriore aspetto riguarda le prenotazioni degli utenti e le visite mediche. Il sistema deve impedire che uno stesso UtenteRegistrato effettui più prenotazioni nella medesima fascia oraria, sia per le lezioni sia per le visite mediche. Analogamente, deve essere gestita la possibilità che più utenti si iscrivano contemporaneamente allo stesso corso.

Bisogna, inoltre, prestare attenzione a tutte le variazioni dei corsi, dato che queste possono influenzare i dati relativi alle lezioni programmate e prenotazioni. Il sistema deve evitare che modifiche concorrenti producano inconsistenze nei dati o informazioni non aggiornate per tutti gli utenti interessati.

Anche la gestione dei Ticket richiede attenzione alla concorrenza: due AddettiSegreteria potrebbero intervenire contemporaneamente sullo stesso Ticket, modificandone lo stato o inserendo nuove Note. Analogamente, due Medici potrebbero operare contemporaneamente sulla stessa VisitaMedica, rendendo necessario preservare la coerenza delle informazioni registrate.

Infine, il sistema deve gestire le operazioni del Manager sui corsi in presenza di accessi simultanei da parte degli UtentiRegistrati e dei ResponsabiliCorso. In particolare, le modifiche apportate ai corsi devono essere coerenti con le prenotazioni e le iscrizioni degli utenti e con le informazioni consultate dai ResponsabiliCorso.