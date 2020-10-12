# Come clonare un progetto con Git su VS Code

Se non avete ancora installato VisualStudio Code potete scaricarlo qui: https://code.visualstudio.com/download

Aprire VS Code e installare l'estesione "GitHub Pull Requests and Issues".

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-Plugin-GitHutPullRequestAndIssue.png)


Premendo i tasti Ctrl + Shift + P apparirà una barra di ricerca. Cercare "git clone", inserire l'URL della repository.

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitClone.png)

Vi si chiederà di selezionare una cartella, in questa verrà clonato il progetto. 
A questo punto dovreste vedere sull'Explorer di VS Code la cartella appena creata con i file del progetto.

# Operazioni di Git su VS Code

## Creare un nuovo Branch
In basso troverete una barra azzurra dove verranno riportate alcune informazioni tra cui il branch su cui state lavorando.
Per creare un nuovo branch bisogna:
* 1 cliccare sul nome del branch che si trova sulla barra azzurra in basso a sinistra;
* 2 cliccare su"create new branch"; 

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitNewBanch.png)

* 3 inserire il nome del nuovo branch;

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitNomeBranch.png)

* 4 selezionare il percorso su cui si vuole creare in nuovo branch;

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitPercorsoBranch.png)

## Spostarsi tra i Branch
Se voglio cambiare il branch su cui lavorare basterà premere il nome del branch sulla barra azzurra il e selezionare nella lista che vi si aprirà
il nuovo branch su cui lavorare.

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioGit-GitSwitchBranch.png)

Noterete che il nome del branch sulla barra azzurra sarà cambiato, se così non fosse allora ripetere l'operazione.


## Effettuare Commit
Vado nella sezione Source Control,noterete che ci sarà un numero di notifica in base a quante modifiche si stanno effettuando. Porre attenzione di essere nel branch desiderato.
Sotto "Changes" troverò i file a cui ho apportato le modifiche salvate. Sopra questa lista troverò una barra
dove andrò a scrivere il commit. Per inviarlo premo sulla spunta soprastante la barra o premo Ctrl + Enter.

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitCommit.png)


## Effettuare Push e Pull
Le operazioni di Push/Pull possono essere eseguite nel seguente modo:
* clicco Ctrl + Shift + P
* scrivo nella barra di ricerca " git push" oppure "git pull"

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitPushPull.png)

In alternativa, il push lo potete eseguire cliccando sulla barra azzura i numeri di notifica.

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitPush.png)

# Lavorare in localhost

## creare config.json
Creare dentro il progetto la cartella 'src' e creare al suo interno un file denominato 'config.json'.
Il file sarà strutturato nel seguente modo:
{
    "auth": {
        "accounts": {
          "root": {
            "password": "password"
          }
        }
      },
    "mysql": {
        "servers": {
        "localhost": {
            "address": "127.0.0.1",
            "port": "3306",
            "username": "root",
            "password": "",
            "db": "glisweb"
        }
        },
        "profiles": {
        "TEST": {
            "servers": [
            "localhost"
            ]
          }
        }
    }
}
## eseguire composer
Aprire il Terminal di VS Code, entrare dentro la cartella del progetto, esempio C:/xampp/htdocs/glisweb.
Eseguire il comando: composer update

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-LavoroLocalhost-EseguireComposer.png)

## creare il db
Su localhost/phpmyadmin creo un database denominato glisweb. Importo i file : _usr/_database/mysql.schema e  _usr/_database/mysql.data (in questo ordine).

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-LavoroLocalhost-ImportareFileSQL.png)

# Suggerimenti 

## Plugin
Per sfruttare al meglio VS Code vi consiglio di installare alcuni plugin come:
* Doxygen
* Git Graph
* Git History
* Git History Diff
* PHP Intelephese
* Remote SH




[config.json](https://github.com/istricesrl/glisweb/blob/master/_usr/_config/_json/_examples/example.config.json)




