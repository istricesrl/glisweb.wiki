# introduzione
Questa pagina mostra come lavorare sull'host remoto.

## OpenSSH per Windows

### installazione OpenSSH
Per installare OpenSSH con PowerShell, avviate innanzitutto PowerShell come amministratore. Per verificare che le funzionalità di OpenSSH siano disponibili per l'installazione lanciate il comando: 

* `Get-WindowsCapability -Online | ? Name -like 'OpenSSH*'`

**output:** 

`Name  : OpenSSH.Client~~~~0.0.1.0`

`State : NotPresent`

`Name  : OpenSSH.Server~~~~0.0.1.0`

`State : NotPresent`

Quindi installate le funzionalità del server e del client:

* `Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0`

* `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

****output: ****

`Name  : OpenSSH.Client~~~~0.0.1.0`

`State : Present`

`Name  : OpenSSH.Server~~~~0.0.1.0`

`State : Present`

### gestioni delle chiavi host
Sempre dalla PowerShell, lanciate i seguenti comandi:

* `Start-Service sshd`

* `cd ~\.ssh\`

* `ssh-keygen`


Visualizzerete una schermata simile alla seguente (dove "username" è sostituito dal vostro nome utente).

**output:**

`Generating public/private ed25519 key pair.`

`Enter file in which to save the key (C:\Users\username\.ssh\id_rsa):`


Premete INVIO per accettare il valore predefinito oppure specificate il percorso in cui volete che vengano generate le chiavi.
Vi verrà richiesto di usare una passphrase per crittografare i file di chiave privata (anche in questo caso potete premere INVIO, lasciandola così vuota).
A questo punto è stata creata una coppia di chiave pubblica/privata.

### visualizzare la chiave pubblica
Sempre dalla PowerShell entrate nella cartella _.ssh_ : `cd ~\.ssh\`

Lanciate il comando `dir` per visualizzare i file presenti. Quelli con l'estensione '_.pub_' sono le chiavi pubbliche. Supponiamo che il nostro file sia _id_rsa.pub._

Lanciate il comando: `cat .\id_rsa.pub` per ricavare la chiave pubblica.

### Remote SSH su VS Code
Controllate di aver scaricato l'estensione "Remote SSH" su VS Code. Dopodiché : 
1. Cliccate sul quadrato verde in basso a sinistra, si aprirà il prompt;
2. Cliccate sul suggerimento "Connect to Host" 

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareSSH-RemoreSSHVSCode.png)

3. Inserite root@web01.istricesrl.it
4. Selezionate Linux;

Se la connessione è andata a buon fine vi si aprirà una nuova schermata di VS Code :

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareSSH-RemoteSSHVSCode-Connesso.png)










