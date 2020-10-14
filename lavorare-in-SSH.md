# introduzione
Questa pagina mostra come lavorare sull'host remoto.

## OpenSSH per Windows

### installazione OpenSSH
Per installare OpenSSH con PowerShell, avvia innanzitutto PowerShell come amministratore. Per verificare che le funzionalità di OpenSSH siano disponibili per l'installazione:

`Get-WindowsCapability -Online | ? Name -like 'OpenSSH*'`

output: 

`Name  : OpenSSH.Client~~~~0.0.1.0`

`State : NotPresent`

`Name  : OpenSSH.Server~~~~0.0.1.0`

`State : NotPresent`

Quindi installa le funzionalità del server e del client:

`Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0`

`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

output: 

`Name  : OpenSSH.Client~~~~0.0.1.0`

`State : Present`

`Name  : OpenSSH.Server~~~~0.0.1.0`

`State : Present`

### gestioni delle chiavi host
Sempre dalla PowerShell, lanciare i seguenti comandi:

`Start-Service sshd`

`cd ~\.ssh\`

`ssh-keygen`


Verrà visualizzata una schermata simile alla seguente (dove "username" è sostituito dal tuo nome utente).

`Generating public/private ed25519 key pair.`

`Enter file in which to save the key (C:\Users\username\.ssh\id_rsa):`


Premi INVIO per accettare il valore predefinito oppure specificare un percorso in cui vuoi che vengano generate le chiavi.
Ti verrà richiesto di usare una passphrase per crittografare i file di chiave privata (anche in questo caso puoi premere INVIO).
A questo punto è stata creata una coppia di chiave pubblica/privata.

### visualizzare la chiave pubblica
Sempre dalla PowerShell entrate nella cartella .ssh : `cd ~\.ssh\`

Lanciate il comando `dir` per visualizzare i file presenti. Quelli con l'estensione '.pub' sono le chiavi pubblic.
Lancio il comando: `cat .\id_rsa.pub` per ricavare la chiave pubblica.

### Remote SSH su VS Code
Controllo di aver scaricato l'estensione "Remote SSH" su VS Code. Dopodiché : 
1. clicco sul quadrato verde in basso a sinistra, si aprirà il prompt;
2. Cliccate sul suggerimento "Connect to Host" 

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareSSH-RemoreSSHVSCode.png)

3. inserire root@web01.istricesrl.it
4. selezionare Linux;

Se la connessione è andata a buon fine allora vi si aprirà una nuova schermata di VS Code :

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareSSH-RemoteSSHVSCode-Connesso.png)










