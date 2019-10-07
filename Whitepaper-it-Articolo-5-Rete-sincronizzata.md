Ogni *peer* ammesso al circuito **Crypto Hide Coin** ed ha i seguenti oneri:

1. **Verificare l'integrità** della [Transaction Chain](https://github.com/CryptoHideCoin/WhitePaper/wiki/Whitepaper-it-Articolo-3-Il-Registro-Pubblico-Decentralizzato)
2. Gestire le **richieste provenienti dai client** ([Wallet](https://github.com/CryptoHideCoin/WhitePaper/wiki/Whitepaper-it-Articolo-4-I-Wallet)) 
3. Gestire le **richieste di ammissione** provenienti da potenziali nuovi *peer*
4. Gestire le **richieste inoltrate** da altri *peer*
5. **Validare formalmente** le richieste ricevute
6. **Propagare** al network la richiesta validata
7. **Aggiornare la [Transaction Chain](https://github.com/CryptoHideCoin/WhitePaper/wiki/Whitepaper-it-Articolo-3-Il-Registro-Pubblico-Decentralizzato)** con le richieste valide
8. **Propagare la [Transaction Chain](https://github.com/CryptoHideCoin/WhitePaper/wiki/Whitepaper-it-Articolo-3-Il-Registro-Pubblico-Decentralizzato)** locale al network

Ogni *peer* ha il **diritto di ricevere**:

1. I **feedback** provenienti dagli altri *peer* a seguito delle richieste inoltrate
2. Avere **conferma** dagli altri *peer* delle operazioni svolte

Ogni *peer* offre, a garanzia della sua *integrità*, il blocco del valore associato al **wallet**.
Esso sarà confiscato dal network (e redistribuito agli stakers) in caso di palese tentativo di *contraffazione/alterazione* della **Transaction Chain**.

Il *Peer*, per le attività espletate, riceverà una **compenso** proporzionale al *valore posto a garanzia*.

Ogni *peer* sarà sempre aggiornato e sincronizzato con le operazioni annotate da tutti gli altri *peer*.

Tra i *peer* ammessi alla rete è possibile distinguere:

* Gli **Staker** o **Masternode** offrono servizi di rete in cambio di un numero di monete proporzionale a quanto offerto in garanzia
* I **Checker** si limitano ad effettuare il controllo dell'integrità della **[Transaction Chain](https://gitlab.com/Maugeri/decentralizenode/wikis/Articolo-3-Il-Registro-Pubblico-Decentralizzato)** in cambio di monete (non partecipano al consensus). Tra le altre funzioni svolte da questo tipo di peer è anche presente la condivisione dei file della **[Transaction Chain](https://gitlab.com/Maugeri/decentralizenode/wikis/Articolo-3-Il-Registro-Pubblico-Decentralizzato)**
* I **Guest Node** ricevono passivamente feedback degli aggiornamenti della **[Transaction Chain](https://gitlab.com/Maugeri/decentralizenode/wikis/Articolo-3-Il-Registro-Pubblico-Decentralizzato)** senza la partecipazione (e senza essere ricompensati) ai servizi del network 