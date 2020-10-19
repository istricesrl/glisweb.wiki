# introduzione

Questa pagina mostra come creare una form o una subform (tab) in una pagina già esistente.

Supponiamo ad esempio che vogliate aggiungere la tab "cliente" alla form "anagrafica".

![](https://github.com/istricesrl/glisweb/blob/feature/documentazine-sophie/_usr/_docs/_img/AthenaFormSubform-Introduzione-EsempioTabCliente.png)

# procedura

## file da creare o modificare

1. modificate il file page __anagrafica.it-IT.php_
2. create il file __anagrafica.form.cliente.php_
3. create il file _anagrafica.form.cliente.html_

## modificate il file __anagrafica.it-IT.php_

Il file in questione si trova nella cartella: _src/_inc/_pages e contiene le descrizioni delle pagine relative all'entità anagrafica; ogni entità ha solitamente un suo file separato.

La modifica consiste nell'aggiornare il file già esistente aggiungendo un blocco di codice che definisca la nuova pagina con il seguente schema:

* per le pagine "form"
  * l'ID termina per "form"
  * il nome dello schema termina per "form"
  * il nome della macro PHP termina per "form"
    * solitamente viene inclusa anche la macro "_default.form.php"
    * opzionalmente può essere inclusa una macro di default relativa all'entità
  * il nome inizia con quello dell'entità gestita
* per le pagine "form collegate"
  * l'ID contiene "form" e termina con un identificativo descrittivo
  * il nome dello schema contiene "form" e termina con l'identificativo descrittivo
  * il nome della macro PHP contiene "form" e termina con l'identificativo descrittivo
    * solitamente viene inclusa anche la macro "_default.form.php"
    * opzionalmente può essere inclusa una macro di default relativa all'entità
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

## create il file __anagrafica.form.cliente.php_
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

* importare le macro di default:

       //macro di default
       require DIR_SRC_INC_MACRO . '_default.php'

**IMPORTANTE** in questo caso specifico la tab cliente la possono vedere solo i clienti e non altre categorie(esempio gli agenti non possono vederla).
Dunque: oltre alla macro di default importate anche la macro per l'entità anagrafica(_anagrafica.form.default.php), creata sempre nella cartella _macro con (in questo caso) il vincolo che se l'account è cliente allora può vedere la tab, altrimenti no.
Questa dovrete importarla in tutti i file di riferimento alle tab, in modo tale che ogni volta che cambiate pagina tiene conto del vincolo.

## create il file _anagrafica.form.cliente.html_
Questo file dovete crearlo nella cartella _src/_templates/_athena.
In primis il primo blocco del file viene scritto in Twig nel seguente modo:

**esempio primo blocco**

     //esempio primo blocco
     {% import '_bin/_form.html' as frm %}
     {% import 'bin/default.html' as def %}
     {% import 'bin/anagrafica.form.cliente.sub.html' as sub %}        

     {% extends "ext/main.html" %}

     {% block main %}

     {# DEFINIZIONI #}
     {% set table = form.table %}
     {% set ietf = localization.language.ietf %}

     {# ACCOUNT #}
     {% if session.account.id %}
          {% set account = session.account.id %}
     {% else %}
          {% set account = '__null__' %}
     {% endif %}

     {# TIPO DI METODO E ATTIVITA' SVOLTA #}
     {% if request[ table ].id %}
          {% set method = 'update' %}
          {% set activity = 'aggiornamento' %}
          {% set legend = 'aggiornato ' ~ request[ table ][ 'timestamp_aggiornamento' ]|date('Y/m/d H:i:s') %}
     {% else %}
          {% set method = 'post' %}
          {% set activity = 'inserimento' %}
          {% set legend = 'inserimento nuovo oggetto' %}
     {% endif %}

**attenzione qui** l'inclusione del file Twig delle sub dipende dalla pagina in cui vi trovate, quindi ad esempio per la pagina 'anagrafica.form' sarà 'bin/anagrafica.form.sub.html', per 'anagrafica.form.clienti' sarà 'bin/anagrafica.form.clienti.sub.html' eccetera; ovviamente questo è necessario solo se la pagina ha effettivamente dei subform.

**esempio form di gestione**

     // form di getione
     {# FORM DI GESTIONE #}
     <section class="row">
     <div class="col-md-12">
          <form id="form-{{ table }}" class="warning-if-changed" action="{{ page.path[ ietf ] }}" method="post">

          {# CAMPI HIDDEN DI BASE #}
          <input type="hidden" id="id" name="{{ table }}[id]" value="{{ request[ table ].id }}">
          <input type="hidden" id="method" name="{{ table }}[__method__]" value="{{ method }}">
          <input type="hidden" id="reset" name="{{ table }}[__reset__]" value="">
          <input type="hidden" id="timestamp" name="{{ table }}[timestamp_{{ activity }}]" value="{{ 'now'|date('U') }}">
          <input type="hidden" id="account" name="{{ table }}[id_account_{{ activity }}]" value="{{ account }}">
          {% if request.__backurl__ %}{# TODO VEDERE SE FUNZIONA ANCHE COSÌ FUORI DALL'IF #}{% endif %}
          <input type="hidden" id="backurl" name="__backurl__" value="{{ request.__backurl__ }}">

          {# MODULO PRINCIPALE #}
          // in questo modulo inserite il contenuto della tab in html

          //esempio di eventuali subform
          {# SUBFORM SETTORI E ATTIVITA #}
          {{ sub.settori( table, 'anagrafica_settori', 'settori e attività', site, page, pages, localization.language.ietf, etc, request, session ) }}

          //esempio di eventuali bottoni e comandi
          {# BOTTONI E COMANDI DEL MODULO #}
          <fieldset class="form-controls">
          {{ def.controls( page, pages, ietf, session, table, request ) }}
          </fieldset>

### create le eventuali subform
Questi file dovete crearli nella cartella  _src/_templates/_athena/_bin e denominarlo come il file html a cui fa riferimento ma con l'aggiunta di '.sub'. Esempio _anagrafica.form.cliente.sub.html_.

    //esempio subform
    {% macro settori( table, subtable, legend, site, page, pages, lang, etc, request, session ) %}
    {% import '_bin/_form.html' as frm %}
    {% set counter = 0 %}
    <fieldset id="{{ subtable }}">
        {{ frm.subformLegend( subtable, legend ) }}
        {% if request[ table ][ subtable ]|length %}{% set t = request[ table ][ subtable ]|length - 1 %}
        {% else %}{% set t = 0 %}{% endif %}
        {% for i in 0..t %}
        {% set r = request[ table ][ subtable ][ i ] %}
        {% if session.account.id %}{% set account = session.account.id %}{% else %}{% set account = '__null__' %}{% endif %}
        {% if request[ table ][ subtable ][ i ].id %}{% set action = 'aggiornamento' %}
        {% else %}{% set action = 'inserimento' %}{% endif %}
        {% set timestamp = 'now'|date('U') %}
        <div id="{{ subtable }}_{{ i }}">
            {{ frm.input( table, subtable, i, 'id', '', '', request, '', 'hidden' ) }}
            {{ frm.input( table, subtable, i, 'id_anagrafica', '', '', '', '__parent_id__', 'hidden' ) }}
            {{ frm.input( table, subtable, i, 'id_account_' ~ action, '', '', '', account, 'hidden' ) }}
            {{ frm.input( table, subtable, i, 'timestamp_' ~ action, '', '', '', timestamp, 'hidden' ) }}
            <div class="form-group form-row">
                <div class="col">
                    {{ frm.selectBox( table, subtable, i, 'id_settore', '', etc.select.settori, request ) }}
                </div>
                {% if r.id %}
                <div class="col-auto text-right remove-on-duplicate d-print-none">
                    {{ frm.trashButton( table, subtable, page, pages, r, lang, request ) }}
                </div>
                {% endif %}
            </div>
        </div>
        {% endfor %}
        </fieldset>
        {% endmacro %}




