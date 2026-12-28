# Minimal Dark Installer

Installer grafico scuro modulare per pacchetti Linux (`.deb`, `.rpm`, `.pkg.tar.zst`, `.flatpak`, `.flatpakref`, `.AppImage`) con coda/batch, catalogo locale, verifica hash SHA256/MD5, temi CSS e supporto a plugin e aggiornamenti.

---

## 1. Correzioni grafiche incluse (`installer2.py`)

Nella versione aggiornata sono stati sistemati i principali problemi di layout:
* **Impostazioni e versioni**: le righe dei metodi di installazione usano `wraplength` dinamico e un contenitore dedicato per il pulsante `Rimuovi`, evitando tagli a destra negli elenchi lunghi o scrollabili.
* **Informazioni**: la schermata usa una griglia scrollabile con etichette allineate e wrap automatico, evitando il taglio del testo sul lato sinistro.

---

## 2. File per update/versioni e per plugin

* **Update e versioni future (`.json`)**: si caricano da **Impostazioni → Plugin / aggiunte → Carica .json**. Aggiornano `version`, `notes`, `features` (in modo cumulativo), `commands`, `install_methods` e opzionalmente `theme_css`.
  ```json
  {
    "version": "2.2.0",
    "notes": "Supporto archivi .tar.zst",
    "features": ["tar-zst-support"],
    "install_methods": [
      {
        "id": "tar_zst",
        "label": "Archivio (.tar.zst)",
        "extensions": [".tar.zst"],
        "command": "tar -xf {file} -C /tmp"
      }
    ]
  }
  ```
* **Plugin (`.py`)**: si caricano da **Impostazioni → Plugin / aggiunte → Carica .py** (oppure copiandoli in `~/.local/share/minimal-installer/plugins/`). Devono esporre `register(app)` e opzionalmente `PLUGIN_META` (`id`, `name`, `version`, `locked`). I moduli con `locked: True` (come `plugin.py`) non possono essere disattivati.
* **Modifiche al codice base**: si applicano su `installer2.py` e si ricompila il binario prima del rilascio.

---

## 3. Compilazione con `python3` e `install.sh`

### Compilazione del binario (`dist/Installer`)

```bash
cd ~/Documenti/Installer/new-installer

python3 -m PyInstaller --noconfirm --clean --onefile --windowed \
  --distpath dist \
  --workpath build \
  --specpath build \
  --name "Installer" \
  --add-data "logo.png:." \
  installer2.py
```

### `install.sh` aggiornato

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
ENTRY_SCRIPT="$SCRIPT_DIR/installer2.py"
DIST_BIN="$SCRIPT_DIR/dist/Installer"
PKG_BIN="$SCRIPT_DIR/Installer"
TARGET_BIN="/usr/local/bin/Installer"
ICON_TARGET="/usr/share/icons/hicolor/256x256/apps/minimal-installer.png"
DESKTOP_DIR="$HOME/.local/share/applications"
DATA_DIR="$HOME/.local/share/minimal-installer"

BUILD_BIN=0
for arg in "$@"; do
    case "$arg" in
        --build|-b) BUILD_BIN=1 ;;
    esac
done

compile_installer() {
    if [ ! -f "$ENTRY_SCRIPT" ]; then
        echo "[!] File sorgente non trovato: $ENTRY_SCRIPT" >&2
        exit 1
    fi
    if ! python3 -m PyInstaller --version >/dev/null 2>&1; then
        echo "[!] PyInstaller non trovato per python3." >&2
        exit 1
    fi

    echo "[+] Compilo installer2.py con python3 -m PyInstaller..."
    ADD_DATA=()
    if [ -f "$SCRIPT_DIR/logo.png" ]; then
        ADD_DATA=(--add-data "$SCRIPT_DIR/logo.png:.")
    fi

    DND_ARGS=()
    if python3 -c "import tkinterdnd2" >/dev/null 2>&1; then
        DND_ARGS=(--collect-all tkinterdnd2)
    fi

    python3 -m PyInstaller --noconfirm --clean --onefile --windowed \
        --distpath "$SCRIPT_DIR/dist" \
        --workpath "$SCRIPT_DIR/build" \
        --specpath "$SCRIPT_DIR/build" \
        --name "Installer" \
        "${ADD_DATA[@]}" \
        "${DND_ARGS[@]}" \
        "$ENTRY_SCRIPT"
}

if [ "$BUILD_BIN" -eq 1 ]; then
    compile_installer
fi

if [ -x "$PKG_BIN" ]; then
    echo "[+] Installo binario da pacchetto..."
    sudo install -Dm755 "$PKG_BIN" "$TARGET_BIN"
elif [ -x "$DIST_BIN" ]; then
    echo "[+] Installo binario compilato da dist/Installer..."
    sudo install -Dm755 "$DIST_BIN" "$TARGET_BIN"
elif [ -f "$ENTRY_SCRIPT" ]; then
    compile_installer
    echo "[+] Installo binario compilato da dist/Installer..."
    sudo install -Dm755 "$DIST_BIN" "$TARGET_BIN"
else
    echo "[!] Nessun eseguibile o sorgente trovato." >&2
    exit 1
fi

if [ -f "$SCRIPT_DIR/logo.png" ]; then
    echo "[+] Installo icona..."
    sudo install -Dm644 "$SCRIPT_DIR/logo.png" "$ICON_TARGET"
    sudo gtk-update-icon-cache -f -t /usr/share/icons/hicolor 2>/dev/null || true
fi

mkdir -p "$DESKTOP_DIR"
if [ -f "$SCRIPT_DIR/Installer.desktop" ]; then
    cp "$SCRIPT_DIR/Installer.desktop" "$DESKTOP_DIR/Installer.desktop"
fi

mkdir -p \
    "$DATA_DIR/plugins" \
    "$DATA_DIR/versions" \
    "$DATA_DIR/backups" \
    "$DATA_DIR/salvataggi"

if [ -d "$SCRIPT_DIR/plugins" ]; then
    cp -n "$SCRIPT_DIR/plugins/"*.py "$DATA_DIR/plugins/" 2>/dev/null || true
fi

if [ -d "$SCRIPT_DIR/themes" ]; then
    cp -n "$SCRIPT_DIR/themes/"*.css "$DATA_DIR/" 2>/dev/null || true
fi

if command -v update-desktop-database >/dev/null 2>&1; then
    update-desktop-database "$DESKTOP_DIR" 2>/dev/null || true
fi

echo "[OK] Installazione completata: $TARGET_BIN"
```

---

## 4. Cartella `installer-pkg` e pubblicazione

### Contenuto di `installer-pkg/`

```text
installer-pkg/
├── Installer              # binario compilato (da dist/Installer), eseguibile
├── install.sh             # script di installazione (copia binario, icona, .desktop e cartelle dati)
├── Installer.desktop      # Exec=/usr/local/bin/Installer %f e Icon=minimal-installer
├── logo.png               # icona dell'app
├── README.md              # documentazione per l'utente
├── plugins/               # consigliato: plugin.py (gestore bloccato)
└── themes/                # opzionale: 1-2 temi .css d'esempio
```

Da **non** includere: `build/`, `dist/`, `__pycache__/`, `installer2.py` (se distribuisci solo il binario) e dati personali in `~/.local/share/minimal-installer/` (`vault_pin.json`, `salvataggi/`, `backups/`, `config.json`).

### Preparazione archivio (`.tar.gz` + `.sha256`) o `.deb`

* **Archivio di rilascio (consigliato su Linux, preserva `+x`)**:
  ```bash
  cd ~/Documenti/Installer/new-installer
  tar -czf minimal-dark-installer-2.1.0-linux-amd64.tar.gz installer-pkg
  sha256sum minimal-dark-installer-2.1.0-linux-amd64.tar.gz > minimal-dark-installer-2.1.0-linux-amd64.tar.gz.sha256
  ```
* **Pacchetto `.deb` opzionale** (per Debian/Ubuntu/Pop!_OS): impacchettare `usr/local/bin/Installer`, `usr/share/applications/Installer.desktop`, `usr/share/icons/hicolor/256x256/apps/minimal-installer.png` e `DEBIAN/control`, poi compilare con `dpkg-deb --build --root-owner-group`.

### Come lo scaricano e lo installano gli utenti

1. Scaricare l'archivio (e il `.sha256` se presente) dalla pagina di rilascio (es. GitHub Releases).
2. Verificare l'integrità: `sha256sum -c minimal-dark-installer-2.1.0-linux-amd64.tar.gz.sha256`.
3. Estrarre: `tar -xzf minimal-dark-installer-2.1.0-linux-amd64.tar.gz && cd installer-pkg`.
4. Installare: `chmod +x install.sh && ./install.sh` (non serve `--build` per il pacchetto già compilato).
5. Avviare dal menu applicazioni o da terminale con `Installer`.

---

## 5. Struttura sul filesystem del PC

```text
~/.local/share/minimal-installer/
├── config.json          # configurazione attiva
├── theme.css            # tema CSS attivo
├── version.json         # versione attiva e note
├── installed_history.json
├── vault_pin.json       # PIN (creato al primo avvio)
├── plugins/             # plugin .py (es. plugin.py bloccato)
├── versions/            # store configurazioni per versione
├── backups/             # snapshot / versioni precedenti
├── salvataggi/          # salvataggi privati (vault: Ctrl+Alt+S)
└── venv/                # ambiente virtuale opzionale
```

---

## 6. Come creare un proprio tema CSS

Il parser interno (`parse_css_theme`) legge colori esadecimali a 6 cifre (`#RRGGBB`) terminati da `;` e ignora i commenti `/* ... */`.

| Variabile CSS | Ruolo nell'interfaccia | Alias accettati |
| :--- | :--- | :--- |
| `--bg` | Sfondo principale | `--background`, `--background-color` |
| `--sidebar-bg` | Sfondo della barra laterale | `--sidebar_bg` |
| `--surface` | Card, pannelli e contenitori | — |
| `--surface-active` | Stato attivo / hover delle superfici | `--surface_active` |
| `--border` | Bordi di card, campi e pulsanti | `--border-color` |
| `--accent` | Colore principale / indicatori / azioni | — |
| `--accent-hover` | Hover del colore principale | `--accent_hover` |
| `--text` | Testo principale | `--color` |
| `--muted` | Testo secondario / etichette | — |
| `--danger` | Azioni distruttive / errori | — |
| `--danger-hover` | Hover delle azioni distruttive | `--danger_hover` |

```css
/* Esempio: mio-tema.css */
:root {
  --bg: #0B0D12;
  --sidebar-bg: #10131A;
  --surface: #151922;
  --surface-active: #1E2432;
  --border: #2A3244;
  --accent: #3B82F6;
  --accent-hover: #60A5FA;
  --text: #F4F6FB;
  --muted: #8D96A8;
  --danger: #EF4444;
  --danger-hover: #F87171;
}
```

Per applicarlo: **Impostazioni → Scegli .css**; usa **Ricarica** dopo modifiche manuali o **Default** per ripristinare.

---

## 7. Disinstallazione

Dall'app (**Rimuovi app**) oppure rimuovendo `/usr/local/bin/Installer`, `~/.local/share/applications/Installer.desktop` e `~/.local/share/minimal-installer/`.
