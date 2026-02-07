# URBAN FANTASY THEME - Documentazione

## 🎨 Tema Urban Fantasy per GDRCD

Un tema moderno e responsive con stile **urban fantasy / dark fantasy anime** per il sistema GDRCD Play By Chat.

---

## ✨ Caratteristiche

- **Design Moderno**: Interfaccia pulita con palette colori viola/rosa/nero
- **Responsive**: Ottimizzato per desktop, tablet e mobile
- **Urban Fantasy**: Estetica dark fantasy anime contemporanea
- **Scheda Personaggio Personalizzabile**: Layout sidebar + area libera per HTML/CSS custom
- **Animazioni Fluide**: Transizioni e effetti smooth
- **Accessibilità**: Design inclusivo e leggibile

---

## 📦 Contenuto del Tema

### File CSS Principali

```
themes/urban_fantasy/
├── main.css          # Stili generali, layout, forms, messaggi
├── scheda.css        # Scheda personaggio (sidebar + scheda libera)
├── presenti.css      # Lista presenti con stati
├── chat.css          # Finestra di gioco e chat
├── messaggi.css      # Sistema messaggi privati
├── forum.css         # Sistema forum/discussioni
└── imgs/             # Cartella immagini del tema
    ├── guilds/
    ├── items/
    ├── locations/
    ├── maps/
    ├── menus/
    └── races/

themes/homepage/urban_fantasy/
└── homepage.css      # Pagina di login
```

---

## 🚀 Installazione

### Passo 1: Verifica Struttura

Assicurati che la cartella `themes/urban_fantasy` esista con tutti i file CSS:

```bash
themes/urban_fantasy/main.css
themes/urban_fantasy/scheda.css
themes/urban_fantasy/presenti.css
themes/urban_fantasy/chat.css
themes/urban_fantasy/messaggi.css
themes/urban_fantasy/forum.css
themes/homepage/urban_fantasy/homepage.css
```

### Passo 2: Configura il Tema

Apri il file **`config.inc.php`** nella root del progetto e modifica:

```php
// CERCA QUESTA SEZIONE NEL FILE CONFIG.INC.PHP

// Tema corrente
$PARAMETERS['themes']['current_theme'] = 'urban_fantasy';

// Tipo di layout (mantieni quello attuale o scegli tra le opzioni disponibili)
$PARAMETERS['themes']['kind_of_layout'] = 'left-right-bottom';
// Opzioni disponibili:
// - 'left-right-bottom' (menu sinistra, presenti destra, chat al centro, form sotto)
// - 'left-bottom' (menu sinistra, tutto il resto al centro)
// - 'left-right' (menu sinistra, presenti destra, chat al centro)
```

### Passo 3: Ricarica la Pagina

Dopo aver salvato `config.inc.php`, ricarica il sito. Il nuovo tema sarà attivo!

---

## 🎨 Palette Colori

Il tema utilizza una palette urban fantasy moderna:

| Colore | Hex | Uso |
|--------|-----|-----|
| Viola Primario | `#6B46C1` | Link, accenti, bordi |
| Viola Chiaro | `#8B5CF6` | Hover, evidenziazioni |
| Rosa Magenta | `#EC4899` | Azioni secondarie, badge |
| Verde Smeraldo | `#10B981` | Successo, online |
| Nero Bluastro | `#0F0F1E` | Sfondo principale |
| Grigio Scuro | `#1A1A2E` | Cards, contenitori |

---

## 📱 Layout Scheda Personaggio

### Struttura

La scheda è divisa in **due sezioni principali**:

#### 1. **Sidebar Laterale** (sinistra, fissa)

Contiene:
- **Avatar/Immagine Profilo** (350px altezza)
- **Nome e Cognome** del personaggio
- **Età**
- **Exp** (con barra di progresso)
- **Stato** (box testuale personalizzabile)
- Bottone "Invia Messaggio"

#### 2. **Scheda Libera** (corpo principale)

Area completamente **personalizzabile** dove l'utente può inserire:
- HTML personalizzato
- CSS custom (inline o tramite `<style>`)
- Immagini di background
- Layout completamente libero

### Come Personalizzare la Scheda Libera

Quando modifichi la scheda dal pannello di gestione, puoi usare HTML completo:

```html
<!-- Esempio di scheda personalizzata -->
<div style="background: linear-gradient(135deg, #0f0f1e 0%, #25253a 100%); padding: 2rem; border-radius: 12px;">
    <h2 style="color: #8B5CF6; text-align: center; margin-bottom: 1.5rem;">Storia del Personaggio</h2>
    
    <p style="color: #E5E7EB; line-height: 1.8; margin-bottom: 1rem;">
        Qui puoi scrivere la storia del tuo personaggio...
    </p>
    
    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 2rem;">
        <div style="background: rgba(255,255,255,0.05); padding: 1rem; border-radius: 8px;">
            <strong style="color: #EC4899;">Abilità Speciale:</strong>
            <p style="color: #D1D5DB;">Descrizione abilità</p>
        </div>
        <div style="background: rgba(255,255,255,0.05); padding: 1rem; border-radius: 8px;">
            <strong style="color: #10B981;">Professione:</strong>
            <p style="color: #D1D5DB;">Nome professione</p>
        </div>
    </div>
</div>
```

### CSS Disponibili nella Scheda

Puoi usare le **variabili CSS** del tema:

```css
/* Variabili disponibili */
--color-primary: #6B46C1
--color-secondary: #EC4899
--color-accent: #10B981
--color-light-1: #F9FAFB
--spacing-md: 1rem
--border-radius-md: 0.5rem
/* ... e molte altre */
```

---

## 🎯 Navigazione Principale

Il menu principale supporta i seguenti link standard (personalizzabili):

- **Home** → Torna alla mappa
- **Gioco** → Entra in gioco / Chat
- **Personaggi** → Lista personaggi e schede
- **Social** → Messaggi e interazioni
- **Diario** → Diario personaggio
- **Info** → Regolamento e ambientazione

### Come Modificare il Menu

Il menu è generato dal PHP. Per cambiare le voci, modifica i file in `pages/` e i parametri in `config.inc.php`.

---

## 👥 Lista Presenti

### Stati Visualizzati

La lista presenti mostra:

- **Nome Personaggio**
- **Stato** con colori distintivi:
  - 🟢 **Online** (verde) → Personaggio attivo
  - 🟡 **In Gioco** (giallo/arancio) → Sta giocando
  - 🔴 **Assente** (rosso) → AFK
  - ⚪ **Offline** (grigio) → Non connesso

### Layout

- **Sidebar Desktop**: Colonna laterale compatta (220px)
- **Mobile**: Lista a schermo intero con card espanse

---

## 💬 Chat di Gioco

### Tipi di Messaggio

Il tema supporta vari tipi di messaggio con stili distinti:

| Tipo | Colore Bordo | Uso |
|------|-------------|-----|
| **A** (Azione) | Verde | Azioni del personaggio |
| **P** (Parlato) | Viola | Dialoghi |
| **M** (Master) | Verde (box) | Messaggi del master |
| **N** (PNG) | Arancio | Personaggi non giocanti |
| **I** (Immagine) | Grigio | Immagini |
| **S** (Sussurro) | Rosa | Messaggi privati |
| **D** (Dado) | Blu | Tiri di dado |
| **C** (Check) | Ciano | Skill check |

### Responsive

- **Desktop**: Form fisso in basso, chat centrale
- **Mobile**: Layout verticale ottimizzato per touch

---

## 📧 Sistema Messaggi

### Caratteristiche

- **Lista messaggi** con anteprima
- **Badge** per messaggi non letti
- **Avatar** mittente
- **Filtri** (Ricevuti/Inviati/Importanti)
- Form **Nuovo Messaggio** con editor

### Visualizzazione

- Desktop: Lista a 2 colonne
- Tablet: Lista singola colonna
- Mobile: Card verticali compatte

---

## 💭 Forum/Discussioni

### Struttura

1. **Categorie** → Contenitori principali
2. **Sezioni** → Sottosezioni tematiche
3. **Discussioni** → Thread di conversazione
4. **Post** → Messaggi singoli

### Design Post

Ogni post include:
- **Avatar autore** (sidebar sinistra)
- **Nome e ruolo**
- **Statistiche utente**
- **Contenuto post** con formattazione
- **Firma** (opzionale)
- **Azioni** (Rispondi, Modifica, Elimina)

---

## 🔧 Personalizzazione Avanzata

### Modificare i Colori

Per cambiare la palette, modifica le variabili CSS in `main.css`:

```css
:root {
    /* Cambia questi valori */
    --color-primary: #TUO_COLORE;
    --color-secondary: #TUO_COLORE;
    --color-accent: #TUO_COLORE;
    /* ... */
}
```

### Aggiungere Sfondi Personalizzati

1. Carica le immagini in `themes/urban_fantasy/imgs/`
2. Modifica i CSS:

```css
body {
    background-image: url('imgs/tuo_sfondo.jpg');
    background-size: cover;
    background-position: center;
}
```

### Modificare Font

Cambia i font in `main.css`:

```css
:root {
    --font-main: 'Tuo Font', 'Segoe UI', sans-serif;
    --font-heading: 'Tuo Font Titoli', sans-serif;
}
```

---

## 🐛 Troubleshooting

### Il tema non si attiva

1. Verifica che `config.inc.php` sia stato modificato correttamente
2. Controlla che tutti i file CSS esistano nella cartella `themes/urban_fantasy/`
3. Svuota la cache del browser (CTRL+F5)

### I colori non si vedono

- Verifica che il browser supporti le variabili CSS (tutti i browser moderni)
- Controlla che non ci siano errori nella console del browser (F12)

### Il responsive non funziona

- Assicurati che non ci siano CSS custom che sovrascrivono le media queries
- Verifica il meta viewport nell'header

### La scheda libera non accetta HTML

- Controlla le impostazioni di sicurezza in `config.inc.php`
- Verifica che i permessi del personaggio consentano l'editing HTML

---

## 📱 Responsive Breakpoints

Il tema utilizza questi breakpoint:

- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px
- **Mobile**: 481px - 768px
- **Mobile Small**: < 480px

---

## ✅ Checklist Post-Installazione

- [ ] Tema attivato in `config.inc.php`
- [ ] Tutti i file CSS presenti
- [ ] Homepage caricata correttamente
- [ ] Login funzionante
- [ ] Menu navigazione visibile
- [ ] Chat responsive
- [ ] Scheda personaggio personalizzabile
- [ ] Lista presenti funzionante
- [ ] Messaggi e forum stilizzati

---

## 🎓 Best Practices

### Per gli Utenti

1. **Scheda Libera**: Usa HTML semantico e CSS inline
2. **Immagini**: Ottimizza le dimensioni (max 200KB per avatar)
3. **Colori**: Usa la palette del tema per coerenza
4. **Mobile**: Testa sempre su smartphone

### Per gli Admin

1. **Backup**: Fai sempre backup prima di modificare il tema
2. **Testa**: Prova su più browser (Chrome, Firefox, Safari)
3. **Performance**: Ottimizza immagini pesanti
4. **Accessibilità**: Mantieni contrasto leggibile

---

## 🆘 Supporto

Per problemi o domande:

1. Controlla la documentazione GDRCD ufficiale
2. Verifica i file di log del server
3. Usa gli strumenti sviluppatore del browser (F12)
4. Consulta la community GDRCD

---

## 📄 Licenza

Questo tema è rilasciato sotto la stessa licenza di GDRCD.

---

## 🙏 Crediti

- **Theme Design**: Urban Fantasy Theme
- **Based on**: GDRCD 5.x
- **Original Advanced Theme**: Blancks

---

## 📝 Changelog

### Versione 1.0 (2026-02-07)

- ✨ Rilascio iniziale
- 🎨 Design urban fantasy moderno
- 📱 Responsive completo
- 🎭 Scheda personaggio con sidebar + area libera
- 💬 Chat con tipologie messaggi colorate
- 👥 Lista presenti con stati
- 📧 Sistema messaggi stilizzato
- 💭 Forum moderno e pulito
- 🏠 Homepage login con design accattivante

---

**Buon gioco! 🎮✨**
