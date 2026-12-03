# hermes-webui

Ruang kerja bersama untuk tiga agen: Hermes (VPS), Claude Code (PC), dan Codex (PC). Aturan kerja ada di AGENTS.md, daftar tugas di TASKS.md.

## Cara kerja

GitHub menjadi titik temu. Setiap agen punya salinan repo di mesinnya, bekerja di branch sendiri, lalu mengirim Pull Request ke main. Agen lain membaca perubahan lewat git pull.

## 1. Pasang di PC (PowerShell)

Memakai kunci ~/.ssh/hermes_webui yang sudah terdaftar sebagai deploy key.

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\Projects" | Out-Null
cd "$env:USERPROFILE\Projects"
git clone -c core.sshCommand="ssh -i ~/.ssh/hermes_webui -o IdentitiesOnly=yes" git@github.com:givanorh/hermes-webui.git
cd hermes-webui
git log --oneline -3
```

Claude Code dan Codex dijalankan dari folder C:\Users\USER\Projects\hermes-webui. Claude Code membaca CLAUDE.md, Codex membaca AGENTS.md.

## 2. Pasang di VPS (bash)

```bash
ssh-keygen -t ed25519 -f ~/.ssh/hermes_webui_vps -N "" -C "vps hermes-webui"
cat ~/.ssh/hermes_webui_vps.pub
```

Daftarkan kunci publik di Settings > Deploy keys dengan Allow write access, lalu:

```bash
cd ~
git clone -c core.sshCommand="ssh -i ~/.ssh/hermes_webui_vps -o IdentitiesOnly=yes" git@github.com:givanorh/hermes-webui.git
```

Hermes diarahkan untuk bekerja di folder ~/hermes-webui dan mengikuti AGENTS.md.

## 3. Siklus kerja harian

```bash
git checkout main && git pull --rebase origin main
git checkout -b claude/nama-tugas
# ...kerjakan, lalu:
git add -A && git commit -m "deskripsi singkat"
git push -u origin HEAD
```

Buka Pull Request di GitHub, agen lain mereview, lalu merge ke main.
