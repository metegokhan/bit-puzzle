# Bit Puzzle Generator / Bit Bulmaca Üretici

**Printable A4 binary (8-bit & 16-bit) data puzzles and learning worksheets for kids — zero dependencies, single HTML file, black-and-white printer friendly.**

*Çocukların 8-bit, 16-bit, 32-bit, 64-bit veri mantığını ve depolama medyalarını somut olarak kavraması için yazdırılabilir siyah-beyaz A4 bulmaca ve öğrenme kağıdı üretici.*

---

## Features / Özellikler

### 4 Interactive Modes / 4 Farklı Mod
1. **Decode (`🔍 Şifre Çöz`):** Encode any secret text into continuous black-and-white (`1`/`0`) squares across a storage medium. All unused capacity is still rendered as empty (`0`) cells so kids grasp fixed storage size and continuity.
2. **Encode Own (`✏️ Sen Şifrele` — Reverse Puzzle):** Prints a completely blank disk/card plus a full alphabet Cheat Sheet on Page 2 so kids can color in `1`s with a pencil and challenge parents to decode their secret message!
3. **Hidden Pixel Art (`🎨 Piksel Resim` — 8×8 Bitmap):** Draw an 8×8 black-and-white image (or pick presets like Rocket, Heart, Alien, Smiley, Star). Each row equals **1 byte (8 bits)**, written directly to any disk format with a blank printable 8×8 grid at the bottom to solve.
4. **8 • 16 • 32 • 64-Bit Comparison Chart (`📏 8–64 Bit Kartı`):** Enter any letter, number, or emoji (`A`, `Ş`, `42`, `2026`, `🚀`) to print a proportional visual poster showing why 8-bit maxes out at `255`, 16-bit at `65,535`, and why emojis need 32-bit!

### 5 Storage Media & Frames / 5 Depolama Formatı
- **🧱 File System Blocks (FS Blocks):** Fixed-size blocks (`BLOCK 00`, `BLOCK 01`, ...) with optional **🔀 Fragmentation (FAT Treasure Hunt)** mode where blocks link in scattered order (`NEXT → B07`, `■ EOF`).
- **📇 Retro Punch Card:** Classic corner-cut binary punch card with row/column markers.
- **💿 CD / DVD Optical Disc:** Concentric circular tracks read clockwise from inner to outer.
- **💽 Hard Disk Drive (HDD):** Metallic enclosure with platter tracks, spindle hub, and actuator arm.
- **💾 3.5" Floppy Disk:** Classic diskette shell with metal shutter and circular magnetic tracks.

### Extra Pedagogical Tools / Ek Öğretici Özellikler
- **8-Bit & 16-Bit Switching:** Compare single-byte encoding (ASCII / ISO-8859-9 Turkish) vs. 2-byte UTF-16 side by side.
- **⚡ Bit-Flip / Scratch Hunt (Error Correction):** Intentionally flips 1–2 bits (with optional `✕` scratch mark and a print-hidden Parent Answer Key) so kids learn how real disc scratches corrupt bits and how to recover them.
- **Smart A4 Cheat Sheet:** Automatically fits at the bottom of Page 1 (with a cut/fold line) or moves cleanly to Page 2 when there are many unique characters.
- **Bilingual (`TR` / `EN`):** Instant language switcher for both the web UI and the printed A4 worksheets.

---

## Usage / Kullanım

No build step, no server, no dependencies required:
1. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
2. Configure your puzzle on the left panel.
3. Click **Print A4 / Save PDF** (`Ctrl+P`). The sidebar hides automatically and only crisp vector A4 sheets are printed.

---

## Deploying to GitHub Pages / GitHub Pages ile Yayınlama

1. Create a new public repository on GitHub (e.g., `bit-puzzle`).
2. Upload `index.html`, `README.md`, and `LICENSE` (or push this folder via Git).
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/root`)**.
4. Your live app will be available at `https://<username>.github.io/bit-puzzle/`.

---

## License

MIT License — see [LICENSE](LICENSE) for details.
