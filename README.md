# Sunmi V2 Toolkit

Toolkit per automatizzare root (Magisk) e installazione recovery (TWRP) su dispositivi Sunmi V2 / V2s / V2 Pro.

## Struttura

- `manifest.yaml` â€“ definizione dei profili (v2, v2s, v2-pro) e percorsi file.
- `bin/` â€“ script di automazione:
  - `01_prepare.sh` â€“ precheck (file, device, root).
  - `02_backup.sh` â€“ backup partizioni boot e recovery.
  - `03_flash_root.sh` â€“ flash boot Magisk-patched.
  - `04_flash_recovery.sh` â€“ flash recovery TWRP.
  - `05_verify.sh` â€“ verifica root e Magisk.
  - `06_restore_stock.sh` â€“ restore boot originale da backup.
- `firmware/` â€“ qui metti scatter, auth, boot_original, boot_magisk_patched, twrp per ogni profilo.
- `tools/` â€“ utility (es. hash_check.sh).
- `logs/` â€“ log operazioni (da integrare se vuoi).
- `backups/` â€“ backup automatici delle partizioni.

## Prerequisiti

- ADB installato e nel PATH.
- Device con:
  - Opzioni sviluppatore attivate
  - Debug USB attivo
  - (Per gli script di flash) root giÃ  presente oppure boot Magisk giÃ  pronto da flashare con SP Flash Tool / mtkclient.
- Firmware specifico per il tuo modello (scatter, auth, boot patched, recovery) nella cartella `firmware/`.

## Compilare il manifest

1. Copia i file firmware in `firmware/v2/`, `firmware/v2s/`, `firmware/v2-pro/` a seconda del modello.
2. Calcola gli hash:
   ```bash
   sha256sum firmware/v2/boot_magisk_patched.img
   sha256sum firmware/v2/twrp.img
   ```
3. Aggiorna `manifest.yaml` con i corretti hash SHA256.

## Utilizzo base

Tutti gli script vanno lanciati dalla radice del repo.

### 1. Precheck

```bash
bash bin/01_prepare.sh v2
# oppure, con seriale specifico:
bash bin/01_prepare.sh v2 <SERIALE>
```

### 2. Backup

```bash
bash bin/02_backup.sh v2
# o con seriale:
bash bin/02_backup.sh v2 <SERIALE>
```

### 3. Flash root (se hai giÃ  un boot Magisk-patched pronto)

```bash
bash bin/03_flash_root.sh v2
# o:
bash bin/03_flash_root.sh v2 <SERIALE>
```

### 4. Flash recovery

```bash
bash bin/04_flash_recovery.sh v2
# o:
bash bin/04_flash_recovery.sh v2 <SERIALE>
```

### 5. Verifica

```bash
bash bin/05_verify.sh
# o:
bash bin/05_verify.sh <SERIALE>
```

### 6. Restore stock (se qualcosa va storto)

```bash
bash bin/06_restore_stock.sh v2
# o:
bash bin/06_restore_stock.sh v2 <SERIALE>
```

## Note importanti

- I comandi `dd` sono pericolosi: usa solo file firmware verificati e hashati.
- Gli script assumono percorsi partizioni tipici di dispositivi MediaTek Sunmi; su varianti diverse potrebbero servire piccoli aggiustamenti.
- Per il root iniziale â€œda zeroâ€ (nessun root presente), usa SP Flash Tool o mtkclient con il bundle firmware completo, poi usa questi script per automatizzare recovery e verifiche.

## Log

Se vuoi loggare le operazioni, puoi avvolgere gli script:

```bash
bash bin/01_prepare.sh v2 2>&1 | tee logs/prepare-$(date +%Y%m%d-%H%M%S).log
```

## Sicurezza

- Mantieni backup delle partizioni originali.
- Usa sempre firmware verificato e hashato.
- Non eseguire script su device di produzione senza averli testati su un device di prova.
