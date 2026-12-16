# Sito personale — Raimondo Galante

Sito statico, senza dipendenze esterne: HTML + CSS + un file JS. Si pubblica gratis in due minuti.

---

## 1. Cosa devi sostituire prima di pubblicare

Apri `index.html` con un qualsiasi editor di testo (Blocco note, TextEdit, VS Code) e cerca questi segnaposto:

| Segnaposto | Dove | Cosa metterci |
|---|---|---|
| `PIATTAFORMA_URL` | sezione "Sostieni" | L'URL della tua campagna di crowdfunding (vedi punto 3) |
| `info@raimondogalante.it` | sezione "Contatti" | La tua email reale |

Fatto questo, il sito è pronto.

---

## 2. Pubblicazione gratuita — GitHub Pages (consigliato)

**Perché GitHub Pages:** gratis, non mette pubblicità, non scade, il sito resta tuo, HTTPS incluso.

### Passaggi

1. Crea un account su **github.com** (gratis).
2. Clicca **New repository** e chiamalo `raimondogalante` (o `sito`). Mettilo **Public**. Crea.
3. Nella pagina del repository: **Add file → Upload files**.
4. Trascina dentro **index.html**, la cartella **css** e la cartella **js**. Conferma con **Commit changes**.
5. Vai su **Settings → Pages** (menu a sinistra).
6. In *Source* scegli **Deploy from a branch**, branch **main**, cartella **/ (root)**. Salva.
7. Aspetta 1-2 minuti. Il sito sarà online a:
   `https://TUONOMEUTENTE.github.io/raimondogalante/`

Il sito resta tuo per sempre, anche se smetti di usare il servizio: hai solo i file.

### Dominio personalizzato (facoltativo, ~10€/anno)

Se vuoi `raimondogalante.it`:
1. Registra il dominio su un provider (Namecheap, Aruba, Cloudflare, Porkbun).
2. In **Settings → Pages → Custom domain** inserisci il dominio.
3. Nel pannello DNS del provider aggiungi i record che GitHub ti indica (di solito 4 record `A` verso gli IP di GitHub + un `CNAME` per `www`).

Senza dominio personalizzato il sito funziona identico, con URL github.io.

### Alternative gratuite, stesso procedimento

- **Netlify** (netlify.com): trascini la cartella intera nel browser, pubblica subito, dominio tipo `nome.netlify.app`. Interfaccia più semplice di GitHub.
- **Cloudflare Pages**: gratis, veloce, ottimo se compri il dominio da loro.
- **Neocities**: gratis, senza pubblicità, orientato ai siti personali.

---

## 3. La campagna di raccolta fondi

Il sito **non** raccoglie pagamenti diretti. Rimanda a una piattaforma che gestisce pagamenti, verifiche antiriciclaggio e conformità fiscale.

### Piattaforme italiane adatte a un progetto culturale personale

**Produzioni dal Basso** (produzionidalbasso.com)
- La più grande community italiana di raccolta fondi, oltre 33 milioni raccolti. Società Benefit.
- **Persone fisiche ammesse**, nessun filtro in ingresso.
- Formula **"Donazione semplice"** — la più adatta al personal fundraising: definisci solo la scadenza (da 1 a 365 giorni), senza budget obbligatorio e senza ricompense. Si raccoglie con PayPal, carta di credito e bonifico.
- **Costi:** 3% + IVA inclusa di commissione di piattaforma, più i costi del metodo di pagamento (1,6% + 0,35€ per carta/bonifico tramite Lemon Way; 3,4% + 0,35€ con PayPal).
- **I fondi sono subito disponibili**, non aspetti la fine della campagna.

**Eppela** (eppela.com)
- Piattaforma storica italiana, oltre 15 anni di attività, specializzata in progetti culturali e creativi.
- **Persone fisiche e giuridiche ammesse.**
- Traguardo minimo 500€; **i fondi si prelevano anche se il traguardo non viene raggiunto.**
- **Costi:** 7% di servizio + 2,90% + 0,25€ per transazione (Stripe).
- Contributo iniziale di 150€ per il pacchetto di servizi, **rimborsato integralmente** se raccogli almeno 1.000€ in 60 giorni.

### Quale scegliere

Per un progetto personale culturale con obiettivo molto alto, **Produzioni dal Basso con "Donazione semplice"** è la via più economica (3% contro 7%) e la più semplice da avviare. Eppela ha più accompagnamento e visibilità presso i bandi culturali.

### Come impostare la campagna — consigli pratici

1. **Non mettere 1.000.000€ come obiettivo di apertura.** Nessuna campagna personale ci arriva, e un obiettivo irraggiungibile scoraggia chi guarda. Imposta un primo traguardo **realistico e dichiarato**: 5.000-20.000€ con una destinazione precisa e verificabile (es. "stampa e distribuzione della nuova raccolta poetica", "produzione di 20 lezioni divulgative gratuite", "cura di un ciclo di incontri"). Metti la cifra più alta come *stretch goal* descritto nel testo, non come numero di raccolta.
2. **Racconta il lavoro, non il bisogno.** Le campagne culturali che funzionano spiegano *cosa verrà prodotto* e *per chi*. Titolo concreto: "Un anno di filosofia e poesia fuori dalle aule" batte "Aiutatemi a diventare ricco".
3. **Aggiorna la campagna ogni 7-10 giorni.** Gli aggiornamenti riportano i donatori sulla pagina e spingono l'algoritmo della piattaforma.
4. **Porta traffico dalle tue reti:** riviste con cui collabori (Asino Rosso, Non Quotidiano), Circolo Scacchistico Estense, rassegne e reading in cui partecipi. Sono i tuoi primi donatori.
5. **Il video (anche solo 90 secondi girato col telefono) aumenta le conversioni in modo sensibile.** Racconta chi sei e cosa farai con i fondi.
6. **Ricompense non economiche funzionano bene in ambito culturale:** una copia firmata, una dedica poetica, una lezione individuale di scacchi, il nome nei ringraziamenti. Su Produzioni dal Basso la formula "Donazione semplice" non le prevede; se le vuoi, usa la formula "Raccogli tutto" (5% di commissione). Su Eppela sono previste.

---

## 4. Aspetti fiscali — da verificare, non da improvvisare

Questa è la parte in cui vale la pena passare da un professionista prima di pubblicare la campagna.

- **Se hai partita IVA o ricevi compensi per attività intellettuale**, i proventi della raccolta possono avere un trattamento fiscale da chiarire con il commercialista.
- **Se sei titolare di pensione d'invalidità civile**, verifica con un patronato o con INPS come i proventi della raccolta interagiscono con la tua prestazione specifica: le regole dipendono dal tipo di trattamento (assegno mensile, pensione di inabilità, indennità di accompagnamento) e dal reddito complessivo.
- **Produzioni dal Basso ed Eppela applicano verifiche antiriciclaggio** sui titolari prima di sbloccare i prelievi: prepara documento d'identità e coordinate bancarie intestate a te.

Una consulenza da un patronato (gratuita) o da un commercialista (50-150€) su questi due punti ti evita problemi molto più costosi.

---

## 5. Se vuoi anche guadagni ricorrenti

Il sostegno una tantum è discontinuo. Per uno stipendio stabile servono entrate ricorrenti:

- **La stessa campagna su piattaforma** può essere rilanciata periodicamente con nuovi traguardi.
- **Patreon** o **Ko-fi**: abbonamento mensile per contenuti esclusivi (saggi in anteprima, commenti, lezioni riservate). Funziona quando c'è già un pubblico.
- **Una mailing list** (MailerLite è gratuito fino a 1.000 iscritti): è il canale che rende possibile ogni lancio, campagna o pubblicazione. Inizia a raccoglierla adesso, anche con poche decine di contatti.
- **Gli e-book** di cui abbiamo parlato nei messaggi precedenti si integrano bene: il sito è la vetrina, la campagna finanzia i progetti più grandi, gli e-book generano il reddito ricorrente.

---

## 6. Struttura dei file

```
sito-rag/
├── index.html              ← la pagina (modifica qui i segnaposto)
├── css/style.css           ← lo stile
├── js/main.js              ← menu mobile e anno nel footer
└── README-PUBBLICAZIONE.md ← questo file
```

Per testare in locale: apri `index.html` con doppio clic nel browser. Funziona subito, senza server.
