# Johnson Banks - Replica Website

Questa è una replica del sito web di Johnson Banks, un'agenzia creativa di branding.

## Struttura del Progetto

```
johnsonbanks-replica/
├── index.html      # Struttura HTML principale
├── styles.css      # Stili CSS completi
├── script.js       # JavaScript per interattività
└── README.md       # Questo file
```

## Caratteristiche

- **Design Moderno**: Layout pulito e minimalista
- **Responsive**: Completamente responsive per tutti i dispositivi
- **Navigazione**: Menu di navigazione con hamburger menu per mobile
- **Animazioni**: Effetti di scroll e animazioni al passaggio del mouse
- **Sezioni**:
  - Hero section con call-to-action
  - Portfolio/Work section
  - About section
  - News section
  - Contact form
  - Footer con social links

## Come Utilizzare

1. Apri il file `index.html` nel tuo browser
2. Personalizza i contenuti modificando l'HTML
3. Modifica i colori e gli stili nel file `styles.css`
4. Aggiungi funzionalità JavaScript in `script.js`

## Personalizzazione

### Colori
Modifica le variabili CSS in `styles.css`:
```css
:root {
    --primary-color: #000000;
    --secondary-color: #ffffff;
    --accent-color: #ff6b6b;
    --text-color: #333333;
    --light-gray: #f5f5f5;
    --gray: #999999;
}
```

### Contenuti
Modifica direttamente il file `index.html` per cambiare testi, immagini e sezioni.

### Immagini
Sostituisci i placeholder delle immagini con immagini reali. Puoi aggiungere immagini nella cartella e referenziarle nell'HTML.

## Compatibilità Webflow

Questo codice può essere facilmente importato in Webflow:
1. Copia il contenuto HTML nelle sezioni Webflow
2. Importa gli stili CSS nelle impostazioni del progetto
3. Aggiungi il JavaScript nelle impostazioni del sito

## Browser Supportati

- Chrome (ultime versioni)
- Firefox (ultime versioni)
- Safari (ultime versioni)
- Edge (ultime versioni)

## Deploy su Vercel

Il sito è pronto per essere deployato su Vercel. Hai due opzioni:

### Opzione 1: Deploy tramite Vercel CLI

1. Installa Vercel CLI (se non l'hai già):
   ```bash
   npm i -g vercel
   ```

2. Nella cartella del progetto, esegui:
   ```bash
   vercel
   ```

3. Segui le istruzioni per completare il deploy

### Opzione 2: Deploy tramite GitHub

1. Crea un repository GitHub e carica i file
2. Vai su [vercel.com](https://vercel.com)
3. Clicca su "New Project"
4. Importa il repository GitHub
5. Vercel rileverà automaticamente che è un sito statico
6. Clicca su "Deploy"

### Opzione 3: Deploy tramite Drag & Drop

1. Vai su [vercel.com](https://vercel.com) e accedi
2. Clicca su "New Project"
3. Seleziona "Upload" o trascina la cartella `johnsonbanks-replica`
4. Vercel deployerà automaticamente il sito

Il sito sarà disponibile su un URL tipo: `https://tuo-progetto.vercel.app`

## Note

Questa è una replica ispirata al design del sito originale. I contenuti sono placeholder e devono essere sostituiti con contenuti reali.

