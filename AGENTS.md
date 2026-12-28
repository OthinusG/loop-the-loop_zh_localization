# Translation workflow

Read README.md, MEMORY.md and localization_standards.md first. Preserve supplied materials in 00–03 and 翻译说明.txt byte for byte. Work from copies of 01 in tmp/. Only translated TXT belongs in 04_交回译稿 alongside the directory marker.

Review each batch against 00_先读/逐句定位和说话人.tsv and neighboring lines. Check returned IDs against the assigned file, scan all returns for duplicates and review terminology and variables. Mark the plan and index together with evidence. Keep runtime checks separate. Use git diff --cached --check for edits. No package manager or build system is required.
