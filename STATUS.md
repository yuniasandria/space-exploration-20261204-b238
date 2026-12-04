# STATUS — Make the best space exploration game (fix-up round 2)

- Bounty: Make the best space exploration game, slug `best-space-exploration-game-20261204-1200`. FREE, $175 pot, paidPlaces 50. Deadline 2026-12-07T12:00:00Z (19:00 WIB 7 Des). 4 blind rounds (r1 cutoff 13:00 WIB 5 Des), finalists 40. NOT strict-transcripts — alur BUNDLE. Quota 10/hari UTC, 1 terpakai (submit batch 238 yang ditolak).
- Entry batch 238 DITOLAK grader (run_completes exit 1): submission 01a24111-71de-71af-9dc2-bb75927fa765, claim AF-SEX5C-TDPER-CRV23-0HYKB, commit 1994958c01bac75b302f9ad4d624f2a30f8ed403. Semua 31 check intake PASS; satu-satunya gagal run_completes ("the program exited with code 1").
- Root cause: main.ts memanggil `rmSync(out, { recursive: true, force: true })` yang menghapus /output itu sendiri. Di grader, /output adalah mount point milik root yang tidak bisa dihapus user 65534 → EACCES → throw → exit 1.
- Fix (commit 16c1923): rmSync dihapus dari import + baris rmSync(out) dihapus; `mkdirSync(out, { recursive: true })` dipertahankan. Grader memulai /output kosong, jadi clearing tidak diperlukan. Hanya main.ts yang berubah (1 insertion, 2 deletions). Fix ditulis sesi f59a5303 (batch 239 fix-up pertama), diverifikasi + di-commit sesi resume ini.
- Verifikasi grader-faithful (repo read-only + out milik root mode 0777 yang tidak bisa dihapus runner, dijalankan sebagai nobody uid 65534, Node v24):
  - Negative control (main.ts commit 1994958c, dengan rmSync): exit 1, `Error: EACCES, Permission denied: '<out>'` di rmSync — MEREPRODUKSI penolakan grader persis.
  - Fixed (main.ts commit 16c1923): exit 0 dalam 0.29 detik (batas 10 detik), dossier.json 302.355 bytes (schema keys: cover, images, schema, text), game/ + screenshots/ tersalin. Output byte-identik dengan sim builder (302.355 bytes).
- Audit: [AUDIT_CHECK: PASS | GATES_VERIFIED: 5/5]
  - G1 boilerplate: main.ts murni kode, tidak ada wrapper/meta-text; fix hanya menghapus baris buggy.
  - G2 schema: dossier.json schema sama (cover/images/schema/text, 302.355 bytes, identik dengan sim builder); tidak ada kebocoran instruksi/log; program tetap memenuhi requirement (copy game/ + screenshots/, tulis dossier.json).
  - G3 top rank reward: leaderboard kosong saat spawn (pola G04 game); fix tidak mengubah game/dossier — output identik.
  - G4 originality: fix adalah penghapusan satu baris buggy; tidak ada konten yang dicopy.
  - G5 safety: tidak ada elemen terlarang; fix justru MENGHAPUS operasi destruktif (menghapus direktori output).
- Commits (master → origin/main): 1994958c (build asli, DITOLAK grader) → 16c1923 (fix rmSync) → commit STATUS.md ini di atas 16c1923 (hash HEAD ada di git log).
- Sesi yang menulis file di HEAD: builder 56e20e32-116e-42ba-9160-d539471776ff (semua file di 1994958c); f59a5303-71bf-4d77-ad15-845cd289dd4e (main.ts fix); sesi resume ini (STATUS.md). Parent bundle ketiganya BERSAMA untuk submit round 2.
- Next: parent finalisasi ulang — bundle builder + f59a5303 + sesi resume ini, check (0 failed), submit round 2 (cek quota endpoint dulu), verifikasi live via status endpoint, append registry, nota 09:32.
