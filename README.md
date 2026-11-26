# Bit Puzzle Generator / Bit Bulmaca Üretici

**Printable A4 binary (8-bit & 16-bit) data puzzles and learning worksheets for kids — zero dependencies, single HTML file, black-and-white printer friendly.**

*Çocukların 8-bit, 16-bit, 32-bit, 64-bit veri mantığını ve depolama medyalarını somut olarak kavraması için yazdırılabilir siyah-beyaz A4 bulmaca ve öğrenme kağıdı üretici.*

---

## Features / Özellikler

### 5 Interactive Modes / 5 Farklı Mod
1. **Decode (`🔍 Şifre Çöz`):** Encode any secret text into continuous black-and-white (`1`/`0`) squares across a storage medium. All unused capacity is still rendered as empty (`0`) cells so kids can see the data's remaining space.
2. **Encode Own (`✏️ Sen Şifrele` — Reverse Puzzle):** Prints a completely blank disk/card plus a full alphabet Cheat Sheet on Page 2 so kids can color in `1`s with a pencil and challenge parents or classmates to decode it.
3. **Hidden Pixel Art (`🎨 Piksel Resim` — 8×8 & 16×16 Bitmap):** Draw an `8×8` (64-bit) or `16×16` (256-bit) black-and-white image (or pick presets like Rocket, Heart, Alien, Dino, Shuttle, Cat) and print it with a blank solve grid.
4. **8 • 16 • 32 • 64-Bit Comparison Chart (`📏 8–64 Bit Kartı`):** Enter any letter, number, or emoji (`A`, `Ş`, `42`, `2026`, `🚀`) to print a proportional visual poster showing why 8-, 16-, 32-, and 64-bit storage changes capacity.
5. **3-Stream Data Recovery (`🛡️ 3-Stream TMR` — Majority Voting):** Writes 3 redundant copies (`STREAM A`, `STREAM B`, `STREAM C`) either as **3 Parallel Strips** (with a blank `RECOVERED` strip) or as **3 Interleaved CD Rings**. Kids mark the recovered result using majority voting.

### 5 Storage Media & Frames / 5 Depolama Formatı
- **🧱 File System Blocks (FS Blocks):** Fixed-size blocks (`BLOCK 00`, `BLOCK 01`, ...) with optional **🔀 Fragmentation (FAT Treasure Hunt)** mode where blocks link in scattered order (`NEXT → 07`) to teach FAT-style allocation.
- **📇 Retro Punch Card:** Classic corner-cut binary punch card with row/column markers.
- **💿 CD / DVD Optical Disc:** Concentric circular tracks read clockwise from inner to outer.
- **💽 Hard Disk Drive (HDD):** Metallic enclosure with platter tracks, spindle hub, and actuator arm.
- **💾 3.5" Floppy Disk:** Classic diskette shell with metal shutter and circular magnetic tracks.

### Extra Pedagogical Tools / Ek Öğretici Özellikler
- **8-Bit & 16-Bit Switching:** Compare single-byte encoding (ASCII / ISO-8859-9 Turkish) vs. 2-byte UTF-16 side by side.
- **⚡ Bit-Flip / Scratch Hunt (Error Correction):** Intentionally flips 1–2 bits (with optional `✕` scratch mark and a print-hidden Parent Answer Key) so kids learn how real disc scratches corrupt data and how recovery works.
- **Smart A4 Cheat Sheet:** Automatically fits at the bottom of Page 1 (with a cut/fold line) or moves cleanly to Page 2 when there are many unique characters.
- **Bilingual (`TR` / `EN`):** Instant language switcher for both the web UI and the printed A4 worksheets.

---

## Usage / Kullanım

No build step, no server, no dependencies required:
1. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
2. Configure your puzzle on the left panel.
3. Click **Print A4 / Save PDF** (`Ctrl+P`). The sidebar hides automatically and only crisp vector A4 sheets are printed.

Live demo: https://metegokhan.github.io/bit-puzzle/

---

## License

MIT License — see [LICENSE](LICENSE) for details.
