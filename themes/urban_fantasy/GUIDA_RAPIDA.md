# 🚀 GUIDA RAPIDA - Urban Fantasy Theme

## Installazione in 3 Step

### ✅ STEP 1: Verifica File

Assicurati che questi file esistano:

```
✓ themes/urban_fantasy/main.css
✓ themes/urban_fantasy/scheda.css
✓ themes/urban_fantasy/presenti.css
✓ themes/urban_fantasy/chat.css
✓ themes/urban_fantasy/messaggi.css
✓ themes/urban_fantasy/forum.css
✓ themes/homepage/urban_fantasy/homepage.css
```

---

### ✅ STEP 2: Modifica Config

Apri **`config.inc.php`** e cambia questa riga:

```php
// CERCA QUESTA RIGA:
$PARAMETERS['themes']['current_theme'] = 'advanced';

// CAMBIALA IN:
$PARAMETERS['themes']['current_theme'] = 'urban_fantasy';
```

**SALVA IL FILE!**

---

### ✅ STEP 3: Ricarica il Sito

1. Apri il browser
2. Vai sul tuo sito GDRCD
3. Premi **CTRL+F5** (refresh forzato)
4. ✨ Il tema è attivo!

---

## 🎨 Personalizzazioni Rapide

### Cambiare i Colori Principali

Apri `themes/urban_fantasy/main.css` e modifica:

```css
:root {
    --color-primary: #6B46C1;      /* Viola - colore principale */
    --color-secondary: #EC4899;     /* Rosa - accenti */
    --color-accent: #10B981;        /* Verde - successo/online */
}
```

### Esempio Scheda Libera

Quando modifichi la scheda personaggio, usa questo HTML come base:

```html
<div style="padding: 2rem; background: linear-gradient(135deg, #1A1A2E 0%, #25253A 100%); border-radius: 12px;">
    <h2 style="color: #8B5CF6; text-align: center; margin-bottom: 1.5rem;">
        STORIA DEL PERSONAGGIO
    </h2>
    
    <p style="color: #E5E7EB; line-height: 1.8;">
        Scrivi qui la storia del tuo personaggio...
    </p>
    
    <div style="margin-top: 2rem; padding: 1rem; background: rgba(107, 70, 193, 0.1); border-left: 4px solid #6B46C1; border-radius: 8px;">
        <strong style="color: #EC4899;">Citazione:</strong>
        <p style="color: #D1D5DB; font-style: italic;">"La tua citazione qui..."</p>
    </div>
</div>
```

---

## 📱 Layout Scheda

```
┌─────────────────────────────────────┐
│ ┌─────────┐  ┌──────────────────┐  │
│ │ SIDEBAR │  │   SCHEDA LIBERA  │  │
│ │         │  │                  │  │
│ │ Avatar  │  │  Area            │  │
│ │ Nome    │  │  Personalizzabile│  │
│ │ Cognome │  │  con HTML/CSS    │  │
│ │ Età     │  │                  │  │
│ │ Exp     │  │                  │  │
│ │ Stato   │  │                  │  │
│ │         │  │                  │  │
│ └─────────┘  └──────────────────┘  │
└─────────────────────────────────────┘
```

- **Sidebar**: Generata automaticamente dal sistema
- **Scheda Libera**: Completamente personalizzabile dall'utente

---

## ❗ Problemi Comuni

### Il tema non si vede

```bash
1. Svuota cache browser (CTRL+F5)
2. Verifica config.inc.php
3. Controlla che i file CSS esistano
```

### La scheda non si personalizza

```bash
1. Vai in "Modifica Scheda"
2. Incolla HTML nel campo "Scheda Libera"
3. Salva
```

### Colori strani su mobile

```bash
1. Verifica che non ci siano CSS custom in conflitto
2. Testa su browser aggiornati
3. Controlla la console errori (F12)
```

---

## 🎯 Menu Principale

Il tema supporta automaticamente questi menu:

- **Home** → Mappa
- **Gioco** → Chat
- **Personaggi** → Lista PG
- **Social** → Messaggi
- **Diario** → Diario PG
- **Info** → Regolamento

Sono gestiti dal sistema PHP, nessuna modifica necessaria!

---

## 🎨 Palette Colori Completa

```css
/* Viola (Primario) */
#6B46C1  --color-primary
#8B5CF6  --color-primary-light
#553C9A  --color-primary-dark

/* Rosa/Magenta (Secondario) */
#EC4899  --color-secondary

/* Verde (Accento/Successo) */
#10B981  --color-accent

/* Ambra (Warning) */
#F59E0B  --color-warning

/* Rosso (Pericolo) */
#EF4444  --color-danger

/* Neri/Grigi */
#0F0F1E  --color-dark-1  (sfondo)
#1A1A2E  --color-dark-2  (cards)
#25253A  --color-dark-3  (elementi)
#2D2D44  --color-dark-4  (bordi)

/* Bianchi/Grigi Chiari */
#F9FAFB  --color-light-1 (testo principale)
#E5E7EB  --color-light-2 (testo secondario)
#D1D5DB  --color-light-3 (testo terziario)
#9CA3AF  --color-light-4 (testo disabilitato)
```

---

## 📦 File Inclusi

```
themes/urban_fantasy/
├── main.css         [23 KB] Layout generale
├── scheda.css       [17 KB] Scheda personaggio
├── presenti.css     [13 KB] Lista presenti
├── chat.css         [14 KB] Chat di gioco
├── messaggi.css     [12 KB] Sistema messaggi
├── forum.css        [14 KB] Forum
├── README.md        [10 KB] Documentazione completa
└── imgs/            Immagini tema

themes/homepage/urban_fantasy/
└── homepage.css     [13 KB] Pagina login
```

**Totale:** ~116 KB CSS + documentazione

---

## ✨ Feature Principali

✅ **Responsive**: Desktop, tablet, mobile  
✅ **Dark Theme**: Ottimizzato per sessioni notturne  
✅ **Scheda Libera**: HTML/CSS personalizzato  
✅ **Stati Presenti**: Online, offline, in gioco, assente  
✅ **Chat Colorata**: Ogni tipo messaggio ha il suo stile  
✅ **Animazioni Smooth**: Transizioni fluide  
✅ **Accessibilità**: Contrasto leggibile  

---

## 🔗 Link Utili

- **Documentazione completa**: `themes/urban_fantasy/README.md`
- **Config GDRCD**: `config.inc.php`
- **Vocabolario**: `vocabulary/IT-it.vocabulary.php`

---

## 🆘 Supporto Rapido

**Problema**: Il tema è bianco/rotto  
**Soluzione**: Verifica che tutti i 7 file CSS esistano

**Problema**: La scheda non si personalizza  
**Soluzione**: Controlla i permessi di modifica scheda in config

**Problema**: Non responsive su mobile  
**Soluzione**: Svuota cache mobile, testa su browser aggiornato

---

## 🎮 Pronto per Giocare!

Dopo l'installazione:

1. ✅ Fai login
2. ✅ Personalizza la tua scheda
3. ✅ Entra in gioco
4. ✅ Divertiti! 🎭

---

**Versione:** 1.0  
**Data:** 2026-02-07  
**Engine:** GDRCD 5.x  
**Licenza:** Open Source  

---

Per dettagli completi leggi `README.md` 📖
