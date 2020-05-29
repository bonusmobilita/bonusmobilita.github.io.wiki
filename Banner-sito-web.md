## Come inserire il banner all'interno del sito.

Per aggiungere il banner nel prorpio sito è sufficente inserire il seguente codice
```
<link href="https://bonusmobilita.github.io/css/bootstrap-italia.min.css" rel="stylesheet">
<div id="banner-comune" data-comune="codice-cataslale"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.3.1/jquery.min.js" crossorigin="anonymous"></script>
<script src="https://bonusmobilita.github.io/js/banner-comune.js"></script>
```

al posto di `codice-catastale` va inserito il codice catastale del comune esempio per Milano:

```
<link href="https://bonusmobilita.github.io/css/bootstrap-italia.min.css" rel="stylesheet">
<div id="banner-comune" data-comune="F205"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.3.1/jquery.min.js" crossorigin="anonymous"></script>
<script src="https://bonusmobilita.github.io/js/banner-comune.js"></script>
```

nel caso in cui il sito utilizzi bootstap-italia e jQuery non è necessario il link al css `<link href="https://bonusmobilita.github.io/css/bootstrap-italia.min.css" rel="stylesheet">` ed il link allo script va inserito al di sotto di quello di jQuery esempio:

```
<div id="banner-comune" data-comune="F205"></div>
...
...
...
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.3.1/jquery.min.js" crossorigin="anonymous"></script>
<script src="https://bonusmobilita.github.io/js/banner-comune.js"></script>
```

il codice `<div id="banner-comune" data-comune="F205"></div>` determina la posizione del banner.

## importente
### Alcuni dati sui comuni potrebbero essere errarti o mancanti, si declina ogni responsabilità. Apro un issue per segnalare eventuali errori o problemi.


