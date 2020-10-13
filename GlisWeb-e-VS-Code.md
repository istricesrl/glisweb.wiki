# introduzione
Questa pagina contiene indicazioni utili nel caso vogliate utilizzare Visual Studio Code per sviluppare siti e applicazioni basate sul framework.

# installare VS Code
Prima di tutto, se non avete ancora installato Visual Studio Code potete scaricarlo qui: https://code.visualstudio.com/download

## estensioni consigliate
Per sfruttare al meglio VS Code vi consigliamo di installare alcuni plugin come:

* Doxygen
* Git Graph
* Git History
* Git History Diff
* Git Pull Requests and Issues
* markdownlint
* PHP Intelephense
* Remote SSH
* Remote SSH: Editing Configuration

# Come clonare un progetto con Git su VS Code
Per prima cosa, aprite la cartella in cui volete clonare GlisWeb, utilizzeremo il plugin Git Pull Requests and Issues:

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-Plugin-GitHutPullRequestAndIssue.png)

Aprite il prompt dei comandi premendo i tasti Ctrl + Shift + P, apparirà una barra per la digitazione dei comandi con suggerimenti a ricerca. Cercate "git clone", confermate il comando con INVIO, inserite l'URL del repository (https://github.com/istricesrl/glisweb).

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitClone.png)

Vi verrà chiesto di selezionare una cartella, in cui verrà clonato il progetto. Una volta fatto questo dovreste vedere sull'Explorer di VS Code la cartella appena creata con i file del progetto.

# Operazioni di Git su VS Code
In questa sezione mostriamo come eseguire le operazioni Git più comuni tramite l'interfaccia di VS Code.

## Creare una nuova Branch
In basso troverete una barra azzurra dove verranno riportate alcune informazioni tra cui la branch su cui state lavorando. Per creare una nuova branch bisogna:

1. cliccare sul nome della branch che si trova sulla barra azzurra in basso a sinistra;
2. cliccare su "create new branch"; 

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitNewBanch.png)

3. inserire il nome della nuova branch;

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitNomeBranch.png)

4. selezionare il percorso in cui si vuole creare la nuova branch;

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitPercorsoBranch.png)

## Spostarsi tra le Branch (checkout)
Se volete cambiare la branch su cui lavorare basterà premere come sopra il nome della branch sulla barra azzurra in basso e selezionare nella lista che vi si aprirà la nuova branch su cui lavorare.

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioGit-GitSwitchBranch.png)

Noterete che il nome della branch sulla barra azzurra sarà cambiato. **ATTENZIONE prima di iniziare a lavorare controllare SEMPRE di essere sulla branch giusta!**

## Effettuare Commit
Per fare il commit del lavoro svolto, andate nella sezione Source Control, noterete sull'icona della sezione un numero di notifica in base a quante modifiche si stanno effettuando. **Porre attenzione di essere nel branch desiderato.**

Sotto "Changes" troverete i file a cui avete apportato le modifiche salvate. Sopra questa lista si trova invece una barra dove potrete scrivere il commento al commit. Per inviare il commit premete sulla spunta soprastante la barra oppure la combinazione Ctrl + Enter.

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitCommit.png)

Sempre in questa sezione, cliccando su un file modificato potete vedere il diff delle modifiche rispetto all'ultimo commit.

## Effettuare Push e Pull
Le operazioni di Push/Pull possono essere eseguite nel seguente modo:

* cliccate Ctrl + Shift + P
* scrivete nella barra di ricerca " git push" oppure "git pull"

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitPushPull.png)

In alternativa, il push lo potete eseguire cliccando sulla barra azzurra i numeri di notifica.

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/VSCode-OperazioniGit-GitPush.png)
