# introduzione
Questa pagina mostra come creare e configurare l'ambiente per lavorare con GlisWeb su localhost.

# lavorare con MS Windows

## installare Xampp
Prima di tutto, se non avete ancora installato Xampp potete scaricarlo 

## eseguire composer
Installare il composer come illustrato [qui](https://getcomposer.org/download/): ; dopo l'installazione riavviare il pc.

Aprite il Terminal di VS Code, entrate dentro la cartella del progetto, esempio C:/xampp/htdocs/glisweb.
Eseguire il comando: `composer update`

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareLocalhost-MSWindows-EseguireComposer.png)

## configuare httpd.conf
Aprite Xampp e modificate il file httpd.conf. Questo serve nel caso in cui i permessi siano negati.

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareLocalhost-InstallazioneAmbiente-XamppHttpd.png)

Controllate che la voce AllowOverride sia settata "All" e che la root sia corretta:

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareLocalhost-InstallazioneAmbiente-FileHttpd.png) 

# lavorare con Ubuntu Linux
TODO

# lavorare con Mac OS
TODO

# creare il file config.json
Creare dentro il progetto la cartella 'src' e creare al suo interno un file denominato 'config.json'.
Il file sarà strutturato nel seguente modo: [config.json](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_config/_json/example.full.json). Dovrete settare la vostra password e il nome del db.

# creare il database
Su localhost/phpmyadmin creo un database denominato glisweb. Importo i file : _usr/_database/mysql.schema e  _usr/_database/mysql.data (in questo ordine).

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/LavorareLocalhost-InstallazioneAmbiente-ImportareFileSQL.png)

