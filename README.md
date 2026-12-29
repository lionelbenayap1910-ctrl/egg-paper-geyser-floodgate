# Egg Pterodactyl: PaperMC (Stable) + GeyserMC

Server Minecraft yang bisa dimasuki pemain Java dan Bedrock.

## Fitur
- PaperMC build STABLE terbaru, diambil otomatis saat instalasi
- Geyser, Floodgate, ViaVersion, ViaBackwards, dan TAB terpasang otomatis
- Port Bedrock disinkronkan setiap server dinyalakan
- Pilihan Java 8, 11, 17, 21, 22, 25 (pakai versi yang didukung Paper terpasang)
- Config yang sudah ada tidak ditimpa saat reinstall

## Cara pasang
1. Download `egg-paper-geyser.json`.
2. Di panel buka **Admin → Nests → Import Egg**, pilih file dan nest.
3. Buat server dengan egg ini.

## Port Bedrock
1. Tambahkan alokasi port kedua (UDP) ke server.
2. Isi variabel **Geyser Port** dengan port tersebut (default `5166`).
3. Restart server.

Kalau Geyser Port kosong, `0`, atau sama dengan port utama, Geyser dimatikan.

## Variabel
| Variabel | Default |
|---|---|
| `SERVER_JARFILE` | `server.jar` |
| `GEYSER_PORT` | `5166` |
| `CONFIG_BASE_URL` | raw URL repo ini (branch `main`) |

## File config
`geyser.yml`, `floodgate.yml`, dan `tab.yml` di repo ini diunduh saat instalasi.

## Author
lionel@serversetup.my.id
