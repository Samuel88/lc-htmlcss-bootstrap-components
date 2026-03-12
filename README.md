# Guida ai Componenti Principali di Bootstrap 5.3

## Introduzione
I componenti di Bootstrap 5.3 sono blocchi pre-costruiti pronti all'uso che semplificano la creazione di interfacce web moderne e responsive. Sono basati su HTML, CSS e JavaScript, e si adattano automaticamente a tutti i dispositivi. Questa guida copre i 7 componenti più importanti per principianti.

**Documentazione ufficiale completa:** [Bootstrap 5.3 Introduction](https://getbootstrap.com/docs/5.3/getting-started/introduction/)

**Per iniziare:** Includi Bootstrap via CDN nel tuo HTML:
```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

## Navbar
**Descrizione:** Barra di navigazione responsive che si trasforma in menu hamburger su mobile. Ideale per header con logo e link principali.

**Documentazione:** [Navbar Docs](https://getbootstrap.com/docs/5.3/components/navbar/)

**Esempio commentato:**
```html
<!-- Navbar con brand, toggler e menu responsive -->
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <!-- Logo/Brand del sito -->
  <a class="navbar-brand" href="#">Logo Sito</a>
  
  <!-- Pulsante hamburger per mobile -->
  <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarMenu">
    <span class="navbar-toggler-icon"></span>
  </button>
  
  <!-- Menu che collassa su mobile -->
  <div class="collapse navbar-collapse" id="navbarMenu">
    <ul class="navbar-nav ms-auto"> <!-- ms-auto allinea a destra -->
      <li class="nav-item">
        <a class="nav-link" href="#">Home</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="#">Servizi</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="#">Contatti</a>
      </li>
    </ul>
  </div>
</nav>
```

## Cards
**Descrizione:** Contenitori flessibili per immagini, testi e pulsanti. Perfetti per griglie di prodotti, articoli o profili utente.

**Documentazione:** [Cards Docs](https://getbootstrap.com/docs/5.3/components/card/)

**Esempio commentato:**
```html
<!-- Card singola con immagine e contenuto -->
<div class="card" style="width: 18rem;">
  <!-- Immagine in cima (opzionale) -->
  <img src="immagine-esempio.jpg" class="card-img-top" alt="Descrizione immagine">
  
  <!-- Corpo della card -->
  <div class="card-body">
    <h5 class="card-title">Titolo Card</h5>
    <p class="card-text">Testo descrittivo breve e interessante.</p>
    <!-- Pulsante di azione -->
    <a href="#" class="btn btn-primary">Scopri di più</a>
  </div>
</div>
```

## Forms
**Descrizione:** Input stilizzati con validazione, layout responsive e supporto per checkbox/radio. Semplici da usare per contatti o login.

**Documentazione:** [Forms Docs](https://getbootstrap.com/docs/5.3/forms/overview/)

**Esempio commentato:**
```html
<!-- Form responsive con griglia -->
<form class="row g-3">
  <!-- Colonna per nome (metà su desktop) -->
  <div class="col-md-6">
    <label for="nomeInput" class="form-label">Nome Completo</label>
    <input type="text" class="form-control" id="nomeInput" placeholder="Inserisci nome">
  </div>
  
  <!-- Colonna per email -->
  <div class="col-md-6">
    <label for="emailInput" class="form-label">Email</label>
    <input type="email" class="form-control" id="emailInput">
  </div>
  
  <!-- Pulsante submit a tutta larghezza -->
  <div class="col-12">
    <button type="submit" class="btn btn-success">Invia Messaggio</button>
  </div>
</form>
```

## Alerts
**Descrizione:** Messaggi di notifica colorati (successo, errore, warning) che si possono chiudere. Utili per feedback utente.

**Documentazione:** [Alerts Docs](https://getbootstrap.com/docs/5.3/components/alerts/)

**Esempio commentato:**
```html
<!-- Alert di successo, dismissibile -->
<div class="alert alert-success alert-dismissible fade show" role="alert">
  <strong>✓ Operazione completata!</strong> Il tuo messaggio è stato inviato.
  <!-- Bottone X per chiudere -->
  <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
</div>

<!-- Alert di errore semplice -->
<div class="alert alert-danger" role="alert">
  ⚠️ Controlla i campi obbligatori!
</div>
```

## Modals
**Descrizione:** Finestre pop-up modali per conferme, form o dettagli extra. Non bloccano il caricamento della pagina.

**Documentazione:** [Modals Docs](https://getbootstrap.com/docs/5.3/components/modal/)

**Esempio commentato:**
```html
<!-- 1. Trigger (pulsante che apre il modal) -->
<button type="button" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#modalEsempio">
  Apri Modal
</button>

<!-- 2. Il modal vero e proprio -->
<div class="modal fade" id="modalEsempio" tabindex="-1">
  <div class="modal-dialog"> <!-- Centrato automaticamente -->
    <div class="modal-content">
      <!-- Header con titolo e X -->
      <div class="modal-header">
        <h5 class="modal-title">Conferma Azione</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      
      <!-- Contenuto -->
      <div class="modal-body">
        Sei sicuro di procedere?
      </div>
      
      <!-- Footer con pulsanti -->
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Annulla</button>
        <button type="button" class="btn btn-danger">Conferma</button>
      </div>
    </div>
  </div>
</div>
```

## Accordion
**Descrizione:** Sezioni collassabili una alla volta. Ottimo per FAQ, menu nidificati o contenuti lunghi.

**Documentazione:** [Accordion Docs](https://getbootstrap.com/docs/5.3/components/accordion/)

**Esempio commentato:**
```html
<!-- Container accordion con ID univoco -->
<div class="accordion" id="accordionFAQ">
  <!-- Prima sezione (aperta di default) -->
  <div class="accordion-item">
    <h2 class="accordion-header">
      <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#sezione1">
        Domanda 1: Cos'è Bootstrap?
      </button>
    </h2>
    <div id="sezione1" class="accordion-collapse collapse show" data-bs-parent="#accordionFAQ">
      <div class="accordion-body">
        Bootstrap è un framework CSS/JS per creare siti responsive velocemente.
      </div>
    </div>
  </div>
  
  <!-- Seconda sezione (chiusa) -->
  <div class="accordion-item">
    <h2 class="accordion-header">
      <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#sezione2">
        Domanda 2: Come si installa?
      </button>
    </h2>
    <div id="sezione2" class="accordion-collapse collapse" data-bs-parent="#accordionFAQ">
      <div class="accordion-body">
        Usa il CDN o scarica i file da getbootstrap.com.
      </div>
    </div>
  </div>
</div>
```

## Offcanvas
**Descrizione:** Pannello laterale che scivola da bordo schermo. Perfetto per menu mobili, filtri o sidebar.

**Documentazione:** [Offcanvas Docs](https://getbootstrap.com/docs/5.3/components/offcanvas/)

**Esempio commentato:**
```html
<!-- 1. Trigger (pulsante hamburger) -->
<button class="btn btn-primary" type="button" data-bs-toggle="offcanvas" data-bs-target="#offcanvasMenu">
  ☰ Apri Menu
</button>

<!-- 2. Offcanvas da sinistra -->
<div class="offcanvas offcanvas-start" tabindex="-1" id="offcanvasMenu">
  <div class="offcanvas-header">
    <!-- Titolo e bottone chiude -->
    <h5 class="offcanvas-title">Menu Principale</h5>
    <button type="button" class="btn-close" data-bs-dismiss="offcanvas"></button>
  </div>
  
  <div class="offcanvas-body">
    <!-- Contenuto: lista nav -->
    <ul class="nav nav-pills flex-column">
      <li class="nav-item">
        <a class="nav-link" href="#">Home</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="#">Profilo</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="#">Impostazioni</a>
      </li>
    </ul>
  </div>
</div>
```