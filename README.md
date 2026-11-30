# datavinz

**Data Engineer orientato a SQL Server.** Progetto processi di caricamento, storicizzazione e monitoraggio con T-SQL e SQL Server Agent.

Qui pubblico le mie soluzioni, organizzate per track tecnologici: ogni repository mostra una soluzione con il codice, le scelte tecniche e i limiti, documentati in italiano.

## Competenze

- **T-SQL:** stored procedure, gestione degli errori con transazioni, SQL dinamico, CTE
- **SQL Server:** SQL Server Agent, Database Mail, SQL Server Audit, viste di sistema per il monitoraggio
- **Modellazione dei dati:** storicizzazione SCD1 e SCD2, cancellazione logica
- **Python:** script di supporto per controlli e automazione

## Track: SQL Server Native

Soluzioni costruite solo con il motore SQL Server, T-SQL e SQL Server Agent, senza strumenti esterni.

| Repository | Che cosa fa |
|---|---|
| [sqlserver-error-handling](https://github.com/datavinz/sqlserver-error-handling) | Modello di stored procedure con `TRY/CATCH`, `XACT_ABORT` e `THROW`: rollback completo, mail di errore e rilancio dell'errore al job |
| [sqlserver-modular-cdc](https://github.com/datavinz/sqlserver-modular-cdc) | Procedura che storicizza una qualsiasi tabella in SCD1, SCD2 o con cancellazione logica, generando l'SQL da pochi parametri |
| [sqlserver-monitoring](https://github.com/datavinz/sqlserver-monitoring) | Monitoraggio dell'istanza: audit con backup giornaliero verificato, storico SCD2 dei permessi, raccolta delle metriche e report mattutino via mail |

## Altri track

Altri track, con tecnologie e architetture diverse, si aggiungeranno qui con la stessa struttura.
