# Patch kustom Hermes Agent

Seri ini memakai basis upstream `NousResearch/hermes-agent@a428f5344f777ccafe389c79d5b09384abef1437`.

1. Patch 0001 menerapkan tema Hermes Orange dan tata letak Models.
2. Patch 0002 memperbarui halaman MCP dan identitas visual sidebar.
3. Patch 0003 menerapkan gaya Hermes Orange ke seluruh halaman bawaan dashboard.
4. Patch 0004 menata ulang ruang kerja Config, Sessions, dan Logs untuk layar desktop.

## Instalasi baru

Jalankan dari root repo `hermes-webui` di Bash. Sesuaikan `../hermes-agent` dengan lokasi clone upstream.

```bash
git -C ../hermes-agent switch -c ui/hermes-orange a428f5344f777ccafe389c79d5b09384abef1437
git -C ../hermes-agent am "$PWD"/patches/0001-*.patch "$PWD"/patches/0002-*.patch "$PWD"/patches/0003-*.patch "$PWD"/patches/0004-*.patch
```

Untuk instalasi yang sudah menjalankan patch 0001, jalankan perintah ini pada branch upstream yang aktif.

```bash
git -C ../hermes-agent am "$PWD"/patches/0002-*.patch "$PWD"/patches/0003-*.patch "$PWD"/patches/0004-*.patch
```

Jika patch 0002 sudah terpasang, terapkan patch 0003 dan 0004.

```bash
git -C ../hermes-agent am "$PWD"/patches/0003-*.patch "$PWD"/patches/0004-*.patch
```

Jika patch 0003 sudah terpasang, terapkan patch 0004 saja.

```bash
git -C ../hermes-agent am "$PWD"/patches/0004-*.patch
```

Build Web UI dari root upstream dengan toolchain yang dipatok di repo. Setelah build berhasil, restart layanan dashboard sesuai konfigurasi instalasi.
