---
theme: default
title: "Componenti Bootstrap 5.3"
lineNumbers: true
highlighter: shiki
info: true
drawings:
  persist: false
transition: slide-left
titleTemplate: '%s'
class: text-sm
css: unocss
---

<style>
.code-sm {
  font-size: 0.75rem;
  line-height: 1;
}

.code-sm pre {
  font-size: 0.75rem;
  line-height: 1;
  padding: 0.5rem !important;
}

.code-sm code {
  font-size: 0.75rem;
  line-height: 1;
}
</style>

# Guida ai Componenti Bootstrap 5.3

## 7 componenti essenziali per sviluppatori

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Premi spazio per il prossimo slide <carbon:arrow-right class="inline"/>
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <span class="text-sm opacity-50">Documentazione:</span>
  <a href="https://getbootstrap.com/docs/5.3/getting-started/introduction/" target="_blank" class="text-sm font-bold opacity-50 hover:opacity-100">
    Bootstrap 5.3 Docs
  </a>
</div>

---
layout: center
class: text-center
---

# Cos'è Bootstrap?

Bootstrap è un framework CSS/JavaScript che fornisce componenti pre-costruiti per creare interfacce web moderne e responsive.

## Vantaggi principali

- **Componenti pre-costruiti** - Pronti all'uso, personalizzabili
- **Responsive design** - Si adatta automaticamente a tutti i dispositivi
- **Basato su HTML, CSS e JavaScript** - Facile da imparare e usare
- **Documentazione completa** - Esempi e guide dettagliate

---
layout: center
---

# Setup CDN

Per iniziare a usare Bootstrap 5.3 nel tuo progetto, includi semplicemente i file CSS e JavaScript via CDN.

Non servono installazioni complesse o build tool - basta aggiungere due righe nel tuo HTML!

## Link utili

- 📚 [Documentazione ufficiale](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
- 🚀 CDN.jsdelivr.net per hosting veloce

## Installazione

```html
<!-- Includi Bootstrap CSS nell'head -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Includi Bootstrap JS prima della chiusura del body -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

---
layout: center
---

# Navbar

**Descrizione:** Barra di navigazione responsive che si trasforma automaticamente in menu hamburger su dispositivi mobili. È il componente ideale per header con logo e link principali di navigazione.

## Caratteristiche

- ✅ Responsive automatico
- ✅ Supporta dropdown e form
- ✅ Colori e stili personalizzabili
- ✅ Accessibility integrata

**Documentazione:** [Navbar Docs](https://getbootstrap.com/docs/5.3/components/navbar/)

---
layout: default
class: code-sm
---

# Navbar - Codice

```html{*}{maxHeight: '350px'}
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
    <ul class="navbar-nav ms-auto">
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

<form action="https://codepen.io/pen/define" method="POST" target="_blank">
  <input type="hidden" name="data" value='
    {
      "title": "Bootstrap Navbar Components",
      "html" :"<!-- Navbar con brand, toggler e menu responsive -->\r\n<nav class=\"navbar navbar-expand-lg navbar-light bg-light\">\r\n  <!-- Logo\/Brand del sito -->\r\n  <a class=\"navbar-brand\" href=\"#\">Logo Sito<\/a>\r\n\r\n  <!-- Pulsante hamburger per mobile -->\r\n  <button class=\"navbar-toggler\" type=\"button\" data-bs-toggle=\"collapse\" data-bs-target=\"#navbarMenu\">\r\n    <span class=\"navbar-toggler-icon\"><\/span>\r\n  <\/button>\r\n\r\n  <!-- Menu che collassa su mobile -->\r\n  <div class=\"collapse navbar-collapse\" id=\"navbarMenu\">\r\n    <ul class=\"navbar-nav ms-auto\">\r\n      <li class=\"nav-item\">\r\n        <a class=\"nav-link\" href=\"#\">Home<\/a>\r\n      <\/li>\r\n      <li class=\"nav-item\">\r\n        <a class=\"nav-link\" href=\"#\">Servizi<\/a>\r\n      <\/li>\r\n      <li class=\"nav-item\">\r\n        <a class=\"nav-link\" href=\"#\">Contatti<\/a>\r\n      <\/li>\r\n    <\/ul>\r\n  <\/div>\r\n<\/nav>",
      "css": "body {}",
      "css_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css",
      "js_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
    }
  '>
  <input type="submit" value="Link al Pen">
</form>

---
layout: center
---

# Cards

**Descrizione:** Contenitori flessibili e versatili per organizzare immagini, testi e pulsanti. Sono perfetti per creare griglie di prodotti, articoli blog o profili utente.

## Caratteristiche

- 🎨 Design modulare e flessibile
- 📐 Responsive out-of-the-box
- 🖼️ Supporto immagini e media
- 🔘 Pulsanti e link integrati

**Documentazione:** [Cards Docs](https://getbootstrap.com/docs/5.3/components/card/)

---
layout: default
class: code-sm
---

# Cards - Codice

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

<form action="https://codepen.io/pen/define" method="POST" target="_blank">
  <input type="hidden" name="data" value='
    {
      "title": "Bootstrap Card Component",
      "html": "<!-- Card singola con immagine e contenuto -->\r\n<div class=\"card\" style=\"width: 18rem;\">\r\n  <!-- Immagine in cima (opzionale) -->\r\n  <img src=\"https://via.placeholder.com/300x200\" class=\"card-img-top\" alt=\"Descrizione immagine\">\r\n\r\n  <!-- Corpo della card -->\r\n  <div class=\"card-body\">\r\n    <h5 class=\"card-title\">Titolo Card<\/h5>\r\n    <p class=\"card-text\">Testo descrittivo breve e interessante.<\/p>\r\n    <!-- Pulsante di azione -->\r\n    <a href=\"#\" class=\"btn btn-primary\">Scopri di più<\/a>\r\n  <\/div>\r\n<\/div>",
      "css": "body { padding: 2rem; }",
      "css_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css",
      "js_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
    }
  '>
  <input type="submit" value="Link al Pen">
</form>

---
layout: center
---

# Forms

**Descrizione:** Input form stilizzati con validazione integrata, layout responsive e supporto per checkbox, radio button e select. Semplici da usare per pagine di contatto, login o registrazione.

## Caratteristiche

- ✅ Validazione integrata
- 📱 Layout responsive automatico
- 🎯 Stati di focus ed errore
- 🔢 Grid system per colonne

**Documentazione:** [Forms Docs](https://getbootstrap.com/docs/5.3/forms/overview/)

---
layout: default
class: code-sm
---

# Forms - Codice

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

<form action="https://codepen.io/pen/define" method="POST" target="_blank">
  <input type="hidden" name="data" value='
    {
      "title": "Bootstrap Form Component",
      "html": "<!-- Form responsive con griglia -->\r\n<form class=\"row g-3\">\r\n  <!-- Colonna per nome (metà su desktop) -->\r\n  <div class=\"col-md-6\">\r\n    <label for=\"nomeInput\" class=\"form-label\">Nome Completo<\/label>\r\n    <input type=\"text\" class=\"form-control\" id=\"nomeInput\" placeholder=\"Inserisci nome\">\r\n  <\/div>\r\n\r\n  <!-- Colonna per email -->\r\n  <div class=\"col-md-6\">\r\n    <label for=\"emailInput\" class=\"form-label\">Email<\/label>\r\n    <input type=\"email\" class=\"form-control\" id=\"emailInput\">\r\n  <\/div>\r\n\r\n  <!-- Pulsante submit a tutta larghezza -->\r\n  <div class=\"col-12\">\r\n    <button type=\"submit\" class=\"btn btn-success\">Invia Messaggio<\/button>\r\n  <\/div>\r\n<\/form>",
      "css": "body { padding: 2rem; }",
      "css_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css",
      "js_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
    }
  '>
  <input type="submit" value="Link al Pen">
</form>

---
layout: center
---

# Alerts

**Descrizione:** Messaggi di notifica colorati per feedback utente - success, errore, warning e info. Gli alerts possono essere dismissible (con pulsante X) e supportano animazioni fade.

## Caratteristiche

- 🎨 4 varianti colorate
- ❌ Opzionale dismissibile
- ✨ Animazioni fade
- 📱 Responsive e accessibili

**Documentazione:** [Alerts Docs](https://getbootstrap.com/docs/5.3/components/alerts/)

---
layout: default
class: code-sm
---

# Alerts - Codice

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

<form action="https://codepen.io/pen/define" method="POST" target="_blank">
  <input type="hidden" name="data" value='
    {
      "title": "Bootstrap Alert Components",
      "html": "<!-- Alert di successo, dismissibile -->\r\n<div class=\"alert alert-success alert-dismissible fade show\" role=\"alert\">\r\n  <strong>✓ Operazione completata!<\/strong> Il tuo messaggio è stato inviato.\r\n  <!-- Bottone X per chiudere -->\r\n  <button type=\"button\" class=\"btn-close\" data-bs-dismiss=\"alert\"><\/button>\r\n<\/div>\r\n\r\n<!-- Alert di errore semplice -->\r\n<div class=\"alert alert-danger\" role=\"alert\">\r\n  ⚠️ Controlla i campi obbligatori!\r\n<\/div>",
      "css": "body { padding: 2rem; }",
      "css_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css",
      "js_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
    }
  '>
  <input type="submit" value="Link al Pen">
</form>

---
layout: center
---

# Modals

**Descrizione:** Finestre pop-up modali per conferme, form o dettagli extra. A differenza degli alert JavaScript nativi, i modals Bootstrap non bloccano il caricamento della pagina e sono completamente personalizzabili.

## Caratteristiche

- 🪟 Overlay con sfondo sfumato
- ✅ Accessibili da keyboard
- 🎨 Header, body e footer separati
- 📱 Responsive su mobile

**Documentazione:** [Modals Docs](https://getbootstrap.com/docs/5.3/components/modal/)

---
layout: default
class: code-sm
---

# Modals - Codice

```html{*}{maxHeight:'350px'}
<!-- 1. Trigger (pulsante che apre il modal) -->
<button type="button" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#modalEsempio">
  Apri Modal
</button>

<!-- 2. Il modal vero e proprio -->
<div class="modal fade" id="modalEsempio" tabindex="-1">
  <div class="modal-dialog">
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

<form action="https://codepen.io/pen/define" method="POST" target="_blank">
  <input type="hidden" name="data" value='
    {
      "title": "Bootstrap Modal Component",
      "html": "<!-- 1. Trigger (pulsante che apre il modal) -->\r\n<button type=\"button\" class=\"btn btn-primary\" data-bs-toggle=\"modal\" data-bs-target=\"#modalEsempio\">\r\n  Apri Modal\r\n<\/button>\r\n\r\n<!-- 2. Il modal vero e proprio -->\r\n<div class=\"modal fade\" id=\"modalEsempio\" tabindex=\"-1\">\r\n  <div class=\"modal-dialog\">\r\n    <div class=\"modal-content\">\r\n      <!-- Header con titolo e X -->\r\n      <div class=\"modal-header\">\r\n        <h5 class=\"modal-title\">Conferma Azione<\/h5>\r\n        <button type=\"button\" class=\"btn-close\" data-bs-dismiss=\"modal\"><\/button>\r\n      <\/div>\r\n\r\n      <!-- Contenuto -->\r\n      <div class=\"modal-body\">\r\n        Sei sicuro di procedere?\r\n      <\/div>\r\n\r\n      <!-- Footer con pulsanti -->\r\n      <div class=\"modal-footer\">\r\n        <button type=\"button\" class=\"btn btn-secondary\" data-bs-dismiss=\"modal\">Annulla<\/button>\r\n        <button type=\"button\" class=\"btn btn-danger\">Conferma<\/button>\r\n      <\/div>\r\n    <\/div>\r\n  <\/div>\r\n<\/div>",
      "css": "body { padding: 2rem; }",
      "css_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css",
      "js_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
    }
  '>
  <input type="submit" value="Link al Pen">
</form>

---
layout: center
---

# Accordion

**Descrizione:** Sezioni collassabili che permettono di mostrare solo una sezione alla volta. È ideale per FAQ, menu nidificati o contenuti lunghi che devono essere organizzati in modo compatto.

## Caratteristiche

- 📂 Una sezione aperta per volta
- ✨ Animazioni smooth
- 🎯 Completamente personalizzabile
- 📱 Responsive e accessibile

**Documentazione:** [Accordion Docs](https://getbootstrap.com/docs/5.3/components/accordion/)

---
layout: default
class: code-sm
---

# Accordion - Codice

```html{*}{maxHeight:'350px'}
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

<form action="https://codepen.io/pen/define" method="POST" target="_blank">
  <input type="hidden" name="data" value='
    {
      "title": "Bootstrap Accordion Component",
      "html": "<!-- Container accordion con ID univoco -->\r\n<div class=\"accordion\" id=\"accordionFAQ\">\r\n  <!-- Prima sezione (aperta di default) -->\r\n  <div class=\"accordion-item\">\r\n    <h2 class=\"accordion-header\">\r\n      <button class=\"accordion-button\" type=\"button\" data-bs-toggle=\"collapse\" data-bs-target=\"#sezione1\">\r\n        Domanda 1: Cosa è Bootstrap?\r\n      <\/button>\r\n    <\/h2>\r\n    <div id=\"sezione1\" class=\"accordion-collapse collapse show\" data-bs-parent=\"#accordionFAQ\">\r\n      <div class=\"accordion-body\">\r\n        Bootstrap è un framework CSS\/JS per creare siti responsive velocemente.\r\n      <\/div>\r\n    <\/div>\r\n  <\/div>\r\n\r\n  <!-- Seconda sezione (chiusa) -->\r\n  <div class=\"accordion-item\">\r\n    <h2 class=\"accordion-header\">\r\n      <button class=\"accordion-button collapsed\" type=\"button\" data-bs-toggle=\"collapse\" data-bs-target=\"#sezione2\">\r\n        Domanda 2: Come si installa?\r\n      <\/button>\r\n    <\/h2>\r\n    <div id=\"sezione2\" class=\"accordion-collapse collapse\" data-bs-parent=\"#accordionFAQ\">\r\n      <div class=\"accordion-body\">\r\n        Usa il CDN o scarica i file da getbootstrap.com.\r\n      <\/div>\r\n    <\/div>\r\n  <\/div>\r\n<\/div>",
      "css_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css",
      "js_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
    }
  '>
  <input type="submit" value="Link al Pen">
</form>

---
layout: center
---

# Offcanvas

**Descrizione:** Pannello laterale che scivola dal bordo dello schermo. È perfetto per menu mobili, barre laterali, filtri o qualsiasi contenuto che deve apparire/disparire con animazione fluida.

## Caratteristiche

- 📱 4 posizioni (top, bottom, left, right)
- ✨ Animazioni slide fluide
- 🎨 Responsive background
- 🪟 Overlay opzionale

**Documentazione:** [Offcanvas Docs](https://getbootstrap.com/docs/5.3/components/offcanvas/)

---
layout: default
class: code-sm
---

# Offcanvas - Codice

```html{*}{maxHeight:'350px'}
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

<form action="https://codepen.io/pen/define" method="POST" target="_blank">
  <input type="hidden" name="data" value='
    {
      "title": "Bootstrap Offcanvas Component",
      "html": "<!-- 1. Trigger (pulsante hamburger) -->\r\n<button class=\"btn btn-primary\" type=\"button\" data-bs-toggle=\"offcanvas\" data-bs-target=\"#offcanvasMenu\">\r\n  ☰ Apri Menu\r\n<\/button>\r\n\r\n<!-- 2. Offcanvas da sinistra -->\r\n<div class=\"offcanvas offcanvas-start\" tabindex=\"-1\" id=\"offcanvasMenu\">\r\n  <div class=\"offcanvas-header\">\r\n    <!-- Titolo e bottone chiude -->\r\n    <h5 class=\"offcanvas-title\">Menu Principale<\/h5>\r\n    <button type=\"button\" class=\"btn-close\" data-bs-dismiss=\"offcanvas\"><\/button>\r\n  <\/div>\r\n\r\n  <div class=\"offcanvas-body\">\r\n    <!-- Contenuto: lista nav -->\r\n    <ul class=\"nav nav-pills flex-column\">\r\n      <li class=\"nav-item\">\r\n        <a class=\"nav-link\" href=\"#\">Home<\/a>\r\n      <\/li>\r\n      <li class=\"nav-item\">\r\n        <a class=\"nav-link\" href=\"#\">Profilo<\/a>\r\n      <\/li>\r\n      <li class=\"nav-item\">\r\n        <a class=\"nav-link\" href=\"#\">Impostazioni<\/a>\r\n      <\/li>\r\n    <\/ul>\r\n  <\/div>\r\n<\/div>",
      "css": "body { padding: 2rem; }",
      "css_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css",
      "js_external": "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
    }
  '>
  <input type="submit" value="Link al Pen">
</form>

---
layout: end
class: text-center
---

# Grazie per l'attenzione!

## Link utili

<div class="grid grid-cols-2 gap-4 pt-8">

  <div>
    <div class="text-sm opacity-50 mb-2">Documentazione</div>
    <a href="https://getbootstrap.com/docs/5.3/getting-started/introduction/" target="_blank" class="text-xl font-bold hover:opacity-75">
      Bootstrap 5.3 Docs
    </a>
  </div>

  <div>
    <div class="text-sm opacity-50 mb-2">Esempi</div>
    <a href="https://getbootstrap.com/docs/5.3/examples/" target="_blank" class="text-xl font-bold hover:opacity-75">
      Bootstrap Examples
    </a>
  </div>

  <div class="col-span-2 pt-4">
    <p class="opacity-75">Esplora gli altri 20+ componenti disponibili!</p>
  </div>

</div>