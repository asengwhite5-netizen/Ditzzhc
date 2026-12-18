# DitzzHc 1.0.0 (Tahap 1: Hack Menu)

Mod client Fabric untuk Minecraft Java 1.21.11 (Mojang mappings, Java 21).

## Build lewat GitHub (HP)
1. Upload semua isi folder ini ke repo GitHub (termasuk folder `.github`).
2. Buka tab **Actions** → workflow **build** → tunggu selesai.
3. Download artifact **DitzzHc-jar**, ekstrak, pakai `DitzzHc-1.0.0.jar` (butuh Fabric API).
Jika build gagal "could not resolve", samakan versi `loader_version`, `loom_version`, `fabric_version`
di `gradle.properties` dengan https://fabricmc.net/develop/ lalu push ulang.

## Membuka menu
- Tombol **Right Shift**, atau ketik perintah chat `/ditzz` (cocok untuk HP).
- Di menu: klik modul → atur setting, klik **Keybind** lalu tekan tombol (ESC batal, DEL hapus).
- Config tersimpan di `config/ditzzhc.json` (rusak → otomatis jadi `.bak` dan kembali default).

## Keybind default
Combat: SlamStun R, Aim Assist Y, Target Info U, Hit Counter I, CPS O, Combo K, Attack Stats Z,
Hitbox V, Auto Mace B, Auto Cancel Shield N, Kill Aura M.
Visual: Anti Invis G, Full Bright H, Entity Highlight J, Crosshair Num1, ESP Num2, Name Tags Num3,
Distance Num4, X-ray Num5.
Entity: Entity Control Num6, Info Num7, Mob Highlight Num8, Tracking Num9, Interaction Num0.
Lainnya: Teleport Num., Cek Posisi Num+, Mini Map Num-, Tphere Num*.
