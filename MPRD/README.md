# MPRD - Modern Pill Run Dialog

Replaces the legacy Windows Run dialog (`Win + R` and Task Manager *Run new task*) with a sleek, floating pill command bar built with **DirectWrite anti-aliased typography**, **live Acrylic backdrop blur**, 8 custom-drawn themes (including `M-11 Legacy` Surface UI and `inBar Solid` / `inBar Blur`), realtime Start Menu & Steam game search, universal domain & native offline detection, inline autocomplete, quick Admin elevation, 9-grid screen positioning, and fluid polish animations.

## Themes & Preview

### 1. MPRD Blur
Seamless dark Acrylic frosted blur with balanced luminosity, soft tint, and subtle micro-grain.

![MPRD Blur](assets/mprd-blur.png)

### 2. MPRD Legacy
Classic solid obsidian matte floating pill with crisp rim lighting and soft diffused shadow.

![MPRD Legacy](assets/mprd-legacy.png)

### 3. M-11 Compact
Ultra-minimalist solid dark single expandable command bar with outline icons, Fluent Liquid Search-to-Guard Admin toggle, and inline unified suggestions list.

![M-11 Compact](assets/m-11_compact.png)

### 4. M-11 Legacy
Tactile Surface UI matte charcoal (`#171717`) unified command palette with specular hairline border, warm amber (`#EAB308`) caret & Admin accents, Fluent Liquid Guard toggle, full-capsule recent-history chips (with per-command permanent `X` delete), and keycap badges.

![M-11 Legacy](assets/m-11_legacy.png)

### 5. Liquid Glass
Translucent convex liquid glass capsule with bright crystalline top/bottom rim reflections, soft bottom internal glow, and a circular right-arrow (`->`) icon-only action button.

![Liquid Glass](assets/liquid-glass.png)

### 6. Midnight Aurora
Deep smoked indigo-obsidian frosted glass with a subtle cyan-to-violet ambient rim gradient.

![Midnight Aurora](assets/aurora-midnight.png)

### 7. inBar Solid
Ultra-minimal borderless pure black (`#000000`) command bar with `#CCCCCC -> #FFFFFF` outline icons, Fluent Liquid Search-to-Guard Admin toggle, horizontally scrollable recent-history chips (with per-command permanent `X` delete), and search preview rows with smart `Open file location` and `>` actions.

![inBar Solid](assets/inbar-solid.png)

### 8. inBar Blur
Minimalist borderless frosted bar matching the Figma Uniform 50 Blur spec (`#000000` at 15% opacity with smooth uniform backdrop blur and `#FFFFFF` 15% hover tiles), paired with Fluent Liquid Guard toggle, scrollable recent-history chips, and smart search preview rows.

![inBar Blur](assets/inbar-blur.png)

## Key Features
- **DirectWrite Smooth Typography** - Crisp grayscale anti-aliased rendering (defaults to **Google Sans**, with graceful fallback to Segoe UI Variable / Segoe UI).
- **Custom with your Favorite Font** - Enter any installed Windows font family directly in Mod Settings.
- **Realtime App, Steam & Web Search** - Instant search across installed Start Menu apps, Desktop shortcuts, all Steam library drives, Windows commands, custom domains/subdomains without `https://`, and default-browser web search with native Windows offline detection (`Sorry, You're offline now.`).
- **9-Grid Position Presets & Optional Remember Dragged Position** - Place MPRD across 9 screen positions (including *Bottom Center* right above the Start menu) and optionally remember your dragged position per Windows user.
- **Task Manager "Run new task" Support** - Works seamlessly in both `explorer.exe` (`Win + R`) and `taskmgr.exe`.
- **Rounded Window (`10% - 50%`) & Responsive Pill Window (`WIDTHxHEIGHT`)** - Customize corner radius and width/height cleanly with automatic icon and typography scaling.
- **Polished Micro-Animations** - Smooth open/close glides, Fluent Liquid Search-to-Guard morph, smooth amber Admin color motion, 1x white luminous border sweep when opening web addresses, and 360-degree icon launch spin.

## Screen Resolution Guide (`1920x1080` and Below)
For **`1920x1080`** displays or smaller, adjust **`Pill Window (px)`** in Windhawk Mod Settings to fit your screen comfortably:

| Screen Resolution | Recommended `Pill Window (px)` |
| :--- | :--- |
| `1280x720` / `1366x768` | `500x54` or `520x56` |
| `1600x900` | `560x58` |
| `1920x1080` (100%-125% DPI) | `580x60` or `520x64` *(default)* |
| `2560x1440` / `4K` | `640x66` or `700x68` |

## Keyboard Shortcuts
- `Enter` - Run command / open app / open web address
- `Ctrl + Shift + Enter` - Run as Administrator
- `Tab` or `Right Arrow` - Accept inline autocomplete suggestion
- `Up` / `Down` - Navigate Run history, apps, & system commands
- `Esc` - Close dropdown or dismiss dialog
- Click the top-left `Switch to Admin` tab or left icon to toggle **Admin Mode**

## Installation

### Option 1: Via Windhawk (Recommended)
1. Open **Windhawk** and go to the **Explore** tab.
2. Search **`MPRD`** or **`Modern Pill Run Dialog`** and click **Install**.

### Option 2: Manual Install
1. Open **Windhawk** and click **`+ Create a new mod`**.
2. Copy the full source code from [`modern-pill-run-dialog.wh.cpp`](./modern-pill-run-dialog.wh.cpp).
3. Paste into the Windhawk editor, click **`Compile Mod`**, then **`Exit Editing Mode`**.

---

# MPRD - Modern Pill Run Dialog (Bahasa Indonesia)

Mengganti dialog Run klasik Windows (`Win + R` dan Task Manager *Run new task*) menjadi *floating pill command bar* yang modern, bersih, dan responsif dengan **render teks DirectWrite anti-pecah**, **efek blur Acrylic live**, 8 pilihan tema (termasuk `M-11 Legacy` Surface UI & `inBar`), pencarian aplikasi & game Steam realtime, deteksi domain universal & status offline, autocomplete instan, mode Admin 1-klik, 9 preset posisi layar, serta animasi polish yang halus.

## Pilihan Tema
1. **MPRD Blur** - Efek blur Acrylic gelap seamless dengan luminosity seimbang, tint halus, dan micro-grain tipis.
2. **MPRD Legacy** - Permukaan gelap obsidian matte solid dengan rim highlight tipis dan bayangan lembut.
3. **M-11 Compact** - UI solid super minimalis dengan satu window menyatu, icon outline bersih, transisi Fluent Liquid Guard, dan daftar saran terintegrasi.
4. **M-11 Legacy** - Tampilan Surface UI matte charcoal (`#171717`) dengan caret kuning amber, kapsul riwayat scroll horizontal (+ hapus permanen per command), dan tombol keycap.
5. **Liquid Glass** - Kapsul liquid glass transparan dengan pantulan rim kaca putih kristal terang di atas/bawah dan tombol lingkaran panah kanan (`->`).
6. **Midnight Aurora** - Kaca gelap indigo-obsidian dengan aksen gradasi rim tipis cyan ke violet.
7. **inBar Solid** - Bar perintah hitam solid (`#000000`) tanpa border dengan icon `#CCCCCC -> #FFFFFF`, Fluent Liquid Search-to-Guard, chip riwayat scroll horizontal (+ hapus permanen `X` per command), serta tombol pintar `Open file location` & `>`.
8. **inBar Blur** - Bar kaca blur halus (Figma Uniform 50 + `#000000` 15% solid) tanpa border dengan hover `#FFFFFF` 15%, Fluent Liquid Guard, chip riwayat scroll horizontal, dan baris hasil pencarian pintar.

## Fitur Utama
- **Teks Mulus DirectWrite** - Bebas pecah/pixelated dengan font default **Google Sans** (otomatis fallback ke Segoe UI Variable / Segoe UI jika belum terinstall).
- **Custom with your Favorite Font** - Ganti font sesuai selera langsung dari form Settings.
- **Pencarian Aplikasi, Steam & Web Realtime** - Cari aplikasi Start Menu, game Steam di semua drive, alamat web/subdomain custom tanpa `https://`, dan pencarian internet ke browser default dengan deteksi offline bawaan Windows (`Sorry, You're offline now.`).
- **9-Grid Posisi Layar & Remember Dragged Position** - Pilih 9 titik posisi (termasuk *Bottom Center* tepat di atas Start Menu) dan opsi simpan posisi drag per akun Windows.
- **Dukungan Task Manager "Run new task"** - Berjalan mulus di `explorer.exe` maupun `taskmgr.exe`.
- **Rounded Window (`10% - 50%`) & Pill Window (px) Responsif** - Custom radius sudut dan ukuran lebar x tinggi secara responsif.
- **Animasi Polish Lengkap** - Animasi buka/tutup halus, Fluent Liquid Search-to-Guard morph, transisi warna kuning Admin, 1x white lighting sweep di border saat membuka web, dan putaran 360-degree bercahaya pada icon kiri.

---

## Credits
Created & maintained by **[darkostepbro](https://github.com/darkostepbro)** (`github.com/darkostepbro`).
