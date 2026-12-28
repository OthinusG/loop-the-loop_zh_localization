# Baseline · 2026-12-28

The supplied export targets PSP reading. No build identifier, IET originals, converter or runtime supplied. TXT and TSV use UTF-8 BOM and CRLF. JSON uses UTF-8 without BOM and LF. Preserve input bytes using Git attributes. Verify with shasum -a 256 -c analysis/inputs.sha256.

Official alignment spans 5,211 reported groups. The match table has 7,478 regular translations and 171 merged positions with 66 filled and 105 blank. Blank continuations belong to their groups. C IDs are independent. The 379 differences need review before classifying reuse, revision or new content. No translated returns yet.

## User decisions
- 2026-12-28: Official Chinese (`03_官方中文`) is used as the terminology baseline, and remaining nouns/terms align with it. However, the official Chinese text itself also needs re-polishing (not just blind copy-paste).
- 2026-12-28: User requires committing and pushing once after each completed file (`git commit` + `git push`).
- 2026-12-28: Completed `04_交回译稿/00_新增说话人.txt` (`[800001]`–`[800251]`, 251 lines).
