# BLUETREF za Premiere Pro – beta

Paket alata za Premiere Pro: titlovi na srpskom (lokalno, bez interneta), Clean Cut (tišine, poštapalice, takeovi), Auto-zoom, efekti na rezu, ducking i glasnoća, Ease, LUT-ovi, SFX.

**Ovo je zatvorena beta za testere. Molim te ne deli link dalje.**

## Preuzimanje

➡️ **[Najnovija verzija (Releases)](../../releases/latest)** → skini `BLUETREF-…-win.zip`

## Instalacija (Windows)

1. Raspakuj ceo zip (desni klik → *Extract All*).
2. Zatvori Premiere Pro.
3. Dupli klik na **Instaliraj BLUETREF.cmd**.
   Ako Windows kaže *„Windows protected your PC”*: **More info → Run anyway** (beta nije potpisana).
4. Sačekaj da piše **GOTOVO** (skida se ~2 GB modela, 5–15 min).
5. Premiere Pro → **Window → Extensions (Legacy) → BLUETREF**.

Treba ti: Windows 10/11, Premiere Pro 2025 ili noviji, ~4 GB prostora. NVIDIA grafička nije obavezna, ali su titlovi sa njom mnogo brži.

### Ako automatska instalacija ne prođe

U zipu je `PROCITAJ.txt` sa ručnom instalacijom (oko 10 minuta): dupli klik na `rucno\Dozvoli plugin.reg`, kopiraš folder `BLUETREF` u `%APPDATA%\Adobe\CEP\extensions` (preimenuješ u `com.bluetref.premiere`) i skineš dva modela u `%APPDATA%\BLUETREF Premiere\models`:

- [ggml-large-v3-turbo.bin](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo.bin) (1,5 GB)
- [bge-m3-Q8_0.gguf](https://huggingface.co/gpustack/bge-m3-GGUF/resolve/main/bge-m3-Q8_0.gguf) (0,6 GB)

Na Windowsu još nema: Quick FX palete i praćenja lica u Auto-zoomu.

Mac verzija: uskoro.

## Kad nešto ne radi

Pošalji screenshot i fajl `%APPDATA%\BLUETREF Premiere\logs\bluetref.log`.

© BLUETREF. Sva prava zadržana. Beta služi samo za testiranje.
