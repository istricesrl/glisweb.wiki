# Lavorare in localhost
Questa pagina mostra come creare e configurare l'ambiente per lavorare con GlisWeb su localhost.

# installare Xampp
Prima di tutto, se non avete ancora installato Xampp potete scaricarlo qui: https://www.apachefriends.org/it/download.html

## lavorare con MS Windows

### eseguire composer
Aprite il Terminal di VS Code, entrate dentro la cartella del progetto, esempio C:/xampp/htdocs/glisweb.
Eseguire il comando: `composer update`

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareLocalhost-MSWindows-EseguireComposer.png)

## lavorare con Ubuntu Linux

## lavorare con Mac OS

## completare l'installazione dell'ambiente
Le seguenti operazioni sono comuni a tutte le piattaforme e concludono l'installazione dell'ambiente.


### configuare httpd.conf
Aprite Xampp e modificate il file httpd.conf. Questo serve nel caso in cui i permessi siano negati.

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareLocalhost-InstallazioneAmbiente-XamppHttpd.png)


Controllate che la voce AllowOverride sia settata "All" e che la root sia corretta:


![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareLocalhost-InstallazioneAmbiente-FileHttpd.png) 


### creare il file config.json
Creare dentro il progetto la cartella 'src' e creare al suo interno un file denominato 'config.json'.
Il file sarà strutturato nel seguente modo: [config.json](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_config/_json/example.full.json). Dovrete settare la vostra password e il nome del db.

### creare il db
Su localhost/phpmyadmin creo un database denominato glisweb. Importo i file : _usr/_database/mysql.schema e  _usr/_database/mysql.data (in questo ordine).

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareLocalhost-InstallazioneAmbiente-ImportareFileSQL.png)

