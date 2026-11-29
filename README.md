# BLUETREF za Premiere Pro – beta

Paket alata za Premiere Pro: titlovi na srpskom (lokalno, bez interneta), Clean Cut (tišine, poštapalice, takeovi), Auto-zoom, efekti na rezu, Ease, ducking i glasnoća, LUT-ovi, SFX.

**Ovo je zatvorena beta za testere. Molim te ne deli link dalje.**

## Instalacija (Windows) – 3 koraka

1. **[Skini BLUETREF-Setup (Releases → najnovija verzija)](../../releases/latest)** – fajl `BLUETREF-Setup-….exe`.
2. Zatvori Premiere Pro, pa dupli klik na `BLUETREF-Setup`, **Next → Install → Finish**.
   Ako Windows kaže *„Windows protected your PC”*: **More info → Run anyway** (beta još nije potpisana).
3. Premiere Pro → **Window → Extensions (Legacy) → BLUETREF**. Prvi put klikni **„Skini sada”** u panelu (modeli za govor, ~2 GB, jednom; posle sve radi bez interneta).

Treba ti: Windows 10/11, Premiere Pro 2025 ili noviji, ~4 GB prostora. NVIDIA grafička nije obavezna, ali su titlovi sa njom mnogo brži (panel sam skine brzu verziju).

Deinstalacija: Windows Settings → Apps → *BLUETREF for Premiere Pro* → Uninstall.

Na Windowsu još nema Quick FX palete i praćenja lica u Auto-zoomu.

## Instalacija (Mac) – 3 koraka

1. **[Skini BLUETREF-…-mac.pkg (Releases → najnovija verzija)](../../releases/latest)**.
2. Zatvori Premiere Pro. Prvi put: **desni klik na pkg → Open → Open** (beta još nije potpisana kod Apple-a; ako i dalje ne da: System Settings → Privacy & Security → **Open Anyway**). Zatim **Continue → Install** (lozinka ne treba).
3. Premiere Pro → **Window → Extensions (Legacy) → BLUETREF**. Prvi put klikni **„Skini sada”** u panelu (modeli za govor, ~2 GB, jednom).

Treba ti: Mac sa Apple čipom (M1 ili noviji), Premiere Pro 2025 ili noviji, ~4 GB prostora. Homebrew i ffmpeg ne trebaju. Quick FX paleta: **⌃ Space** na timeline-u.

Deinstalacija (Mac): obriši folder `~/Library/Application Support/Adobe/CEP/extensions/com.bluetref.premiere`.

### Rezerva: ručna instalacija

Ako instaler ne prođe (npr. antivirus), u istom Release-u je i `BLUETREF-…-win.zip` sa uputstvom `PROCITAJ.txt`.

## Kad nešto ne radi

Pošalji screenshot i log: Windows `%APPDATA%\BLUETREF Premiere\logs\bluetref.log`, Mac `~/Library/Application Support/BLUETREF Premiere/logs/bluetref.log`.

© BLUETREF. Sva prava zadržana. Beta služi samo za testiranje.
