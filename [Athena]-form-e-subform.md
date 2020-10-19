# introduzione

Questa pagina mostra come creare una tab in una page già esistente.

Considerate che vogliate aggiungere la tab "cliente" alla page "anagrafica".

FOTO DELLA TAB CLIENTE

# step:
1. modificate il file page __anagrafica.it-IT.php_
2. create il file __anagrafica.form.cliente.php_
3. create il file _anagrafica.form.cliente.html_

## 1. modificate il file __anagrafica.it-IT.php_

Il file in questione si trova nella cartella: _src/_inc/_pages e contiene le descrizioni delle macro che vengono visualizzate in quella stessa page.
La modifica consiste nell'aggiornare il file già esistente con il seguente schema:
* l'ID termina per "form"
* il nome dello schema termina per "form"
* il nome della macro PHP termina per "form"
* solitamente viene inclusa anche la macro "_default.form.php"
* il nome inizia con quello dell'entità gestita

Esempio:
	// gestione anagrafica cliente

	$p['anagrafica.form.cliente'] = array(
	    'sitemap'		=> false,
	    'title'		=> array( $l		=> 'cliente' ),
	    'h1'		=> array( $l		=> 'cliente' ),
	    'parent'		=> array( 'id'		=> 'anagrafica.form' ),
	    'template'		=> array( 'path'	=> '_src/_templates/_athena/', 'schema' => 'anagrafica.form.cliente.html' ),
	    'macro'		=> array( '_src/_inc/_macro/_anagrafica.form.cliente.php' ),
	    'auth'		=> array( 'groups'	=> array(	'roots', 'staff' ) ),
	    'etc'		=> array( 'tabs'	=> $p['anagrafica.form']['etc']['tabs'] )
);

## 2. create il file __anagrafica.form.cliente.php_
Create il file dentro la cartella _src/_inc/_macro. Il file deve avere la seguente struttura:
* dichiarate la tabella gestita
esempio:

	`$ct['form']['table'] = 'anagrafica';`
* create le varie tendine presenti 
esempio: 

       //tendine settori e attività
       $ct['etc']['select']['settori'] = mysqlCachedIndexedQuery(    //settori = nome dell'entità
       $cf['cache']['index'],
       $cf['memcache']['connection'],
       $cf['mysql']['connection'],
       'SELECT id, __label__ FROM settori_view                       //settori_view = nome della view di riferimento


