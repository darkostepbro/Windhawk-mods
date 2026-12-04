# MCD - Modern Copy Dialog

Modernizes the Windows 11 File Explorer transfer dialog (`OperationStatusWindow`) with a **90 FPS** rendering pipeline (`GDI+` + `Direct2D` + `DirectWrite`), **live frosted glass backdrop blur**, and **11 continuous progress bars** while keeping **100% of Windows' native copy, move, delete, pause/resume, minimize, cancel, and conflict mechanics intact**.

## Themes & Preview

### 1. Smooth Glass (Dark)
Sleek macOS-style translucent dark glass with live backdrop blur, directional specular bevel rim, and frosted glass pills *(paired with **Green Flash** by default)*.

![Smooth Glass Dark](assets/smooth-glass-dark.png)

### 2. Smooth Glass (Light)
True translucent macOS light frosted glass with live backdrop luminosity, top specular sheen, cool bottom bounce, and high-contrast typography.

![Smooth Glass Light](assets/smooth-glass-light.png)

### 3. Legacy
Deep obsidian matte surface (`#14161B`) with crisp hairline borders and Fluent accents.

![Legacy](assets/legacy.png)

### 4. Bright
Clean frosted light Acrylic window designed for bright daytime legibility and sharp visual contrast.

![Bright](assets/bright.png)

### 5. Liquid bar Smooth RGB
Prismatic RGB border progress (`0% -> 100%`) tracing counter-clockwise from top-center around the outer window border with a soft 10% outer glow and a looping Siri aurora center pill.

![Liquid bar Smooth RGB](assets/liquid-bar-rgb.png)

## 11 Continuous Loading Bars (`0% -> 100%`)
1. **Classic bar** — Smooth dark-to-white horizontal gradient with soft leading glow.
2. **Shiny** — Slim recessed capsule with luminous fill and 4-point tip flare.
3. **Liquid bar Smooth RGB** — Counter-clockwise prismatic RGB outer window border progress with 10% outer glow and looping aurora center pill.
4. **Green Flash** *(Default)* — Pitch-black pill track with neon emerald fill, inline `%` lightning badge, and `~ETA`.
5. **Fun - Galaxy** — Cosmic 4-row dot matrix with twinkling stars and drifting motes.
6. **Fun - Singularity** — Gravitational distortion field and luminous event-horizon core.
7. **Fun - Aurora** — Sweeping cyan-emerald aurora curtains across dot columns.
8. **Fun - Starfall** — Violet cosmic gradient with diagonally falling meteor pulses.
9. **Fun - Pixel Comet** — Blue-teal icy streak trails with glinting pixels.
10. **Fun - Supernova** — Magenta shockwave rings and rotating radial starburst flare.
11. **Fun - Eureka** — Deep electric ocean matrix with buoyant rising wave luminescence.

## Key Features
- **Instant Suppression (0ms Native Flash Guard):** Hooks `ShowWindow` cleanly so stock Windows copy dialogs do not flash on screen before MCD attaches.
- **Minimize vs Cancel Separation:** Top-right **Minimize (`-`)** smoothly minimizes to the Windows Taskbar while copying continues with live `ITaskbarList3` progress. **Cancel** opens an `"Are you sure want to cancel ?"` confirmation (`Ok` / `No`) and triggers a full dark blur overlay (`"Hold on. Cancel still process"`) until Windows finishes rolling back cleanly.
- **2-Second Completion Polish:** Holds briefly at `100%` for 2 seconds before switching to `Process Complete!`, `Total : [N]`, `"You can close this dialog"`, and morphing Minimize (`-`) into Exit (`x`).
- **Live Drive Header & Throughput Graph:** Displays `Drive : [Source] -> [Destination]` with crisp vector arrows and an animated **More details** speed graph drawer.
- **Native Pause / Resume & Conflict Sync:** Connected directly to `OperationStatusWindow` via UI Automation (`IUIAutomationTogglePattern`, `IUIAutomationInvokePattern`, `IUIAutomationLegacyIAccessiblePattern`), supporting in-dialog `Replace` / `Skip` conflict resolution and native fallback for complex conflicts.
- **Multi-Transfer Pooling Safety:** Safely detaches reused/pooled Windows Explorer `OperationStatusWindow` HWNDs and restores native dialogs automatically when unloading or updating the mod.

## Mod Settings
| Setting | Options / Default | Description |
| :--- | :--- | :--- |
| **Dialog Theme** | `Smooth Glass (Dark)` *(default)*, `Smooth Glass (Light)`, `Legacy`, `Bright` | Overall card surface optic and ink palette |
| **Loading Bar Theme (1-11)** | `Green Flash` *(default)*, `Liquid bar Smooth RGB`, `Classic bar`, `Shiny`, `Fun - *` | Continuous `0% -> 100%` progress style |
| **Glass Transparency (%)** | `20%`, `40%` *(default)*, `60%`, `80%` | Backdrop blur tint clarity for Glass & Bright themes |
| **Custom Font Family** | `Google Sans` *(default)* | Installed Windows font family (falls back to Segoe UI) |
| **Expand More Details Automatically** | `false` *(default)* / `true` | Auto-expand speed history graph on copy start |
| **Allow Drag Move With Tilt** | `true` *(default)* / `false` | Drag dialog header smoothly across monitors |
| **Enable 90 FPS Polish Animations** | `true` *(default)* / `false` | Smooth open/minimize/details spring transitions |

## Installation

### Option 1: Via Windhawk (Recommended)
1. Open **Windhawk** and go to the **Explore** tab.
2. Search **`MCD`** or **`Modern Copy Dialog`** and click **Install**.

### Option 2: Manual Install
1. Open **Windhawk** and click **`+ Create a new mod`**.
2. Copy the full source code from [`modern-copy-dialog.wh.cpp`](./modern-copy-dialog.wh.cpp).
3. Paste into the Windhawk editor, click **`Compile Mod`**, then **`Exit Editing Mode`**.

---

# MCD - Modern Copy Dialog (Bahasa Indonesia)

Memodernisasi dialog copy/pindah file bawaan Windows 11 File Explorer (`OperationStatusWindow`) dengan pipeline render **90 FPS** (`GDI+` + `Direct2D` + `DirectWrite`), **efek backdrop blur kaca hidup**, dan **11 animasi loading bar kontinu**, tanpa menghilangkan fungsi asli Windows di belakangnya (copy, move, delete, pause/resume, minimize, cancel, maupun konfirmasi replace file).

## Fitur Utama
- **Bebas Kilas Dialog Asli (Hook `ShowWindow`):** Mencegah tampilan dialog copy bawaan Windows muncul sekejap di awal pemindahan file.
- **Pemisahan Tombol Minimize & Cancel:** Tombol **Minimize (`-`)** mengecilkan dialog ke Taskbar sambil proses copy berjalan lengkap dengan progres Taskbar `ITaskbarList3`. Tombol **Cancel** menampilkan konfirmasi `"Are you sure want to cancel ?"` (`Ok` / `No`) lalu popup full dark blur `"Hold on. Cancel still process"` hingga Windows selesai rollback dengan aman.
- **Animasi Selesai 2 Detik:** Saat mencapai `100%`, terdapat jeda 2 detik sebelum judul berubah menjadi `Process Complete!`, `Total : [jumlah]`, label `"You can close this dialog"`, dan tombol `-` berubah mulus menjadi tombol Exit (`x`).
- **Sinkronisasi Pause / Resume & Replace:** Menggunakan UI Automation (`TogglePattern` & `InvokePattern`) sehingga tombol Pause dan tombol konflik (`Replace` / `Skip`) bekerja langsung ke proses Explorer asli.
- **Aman untuk Pemindahan Berulang:** Menangani window pooling `OperationStatusWindow` Windows 11 secara bersih dan otomatis mengembalikan dialog asli saat mod dimatikan.

## Cara Instalasi

### Opsi 1: Lewat Windhawk (Disarankan)
1. Buka aplikasi **Windhawk**, masuk ke tab **Explore**.
2. Cari **`MCD`** atau **`Modern Copy Dialog`**, lalu klik **Install**.

### Opsi 2: Instalasi Manual
1. Buka **Windhawk**, lalu klik **`+ Create a new mod`**.
2. Salin seluruh kode dari [`modern-copy-dialog.wh.cpp`](./modern-copy-dialog.wh.cpp).
3. Tempel ke editor Windhawk, klik **`Compile Mod`**, lalu **`Exit Editing Mode`**.
4. Atur tema (**Smooth Glass Dark/Light**, **Legacy**, **Bright**, **Liquid bar Smooth RGB**, dll.) di tab **Settings**.

---

## Credits
Created & maintained by **[darkostepbro](https://github.com/darkostepbro)** (`github.com/darkostepbro`).
