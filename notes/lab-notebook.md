## 2026-12-06 — 2022 dataset rebuilt at 8325fe2
- Python 3.9 venv + 4 compatibility pins (setuptools<70, protobuf<3.21, libhyperscan5, virtualenv<21)
- download_data.py as documented; interrupted by sleep/OOM/network, rerun after restoring meta/
- 289/295 repos built; 6 removed by the script itself:
- True secrets: 4,540 (vs 4,578 in labels at 8325fe2, 4,583 in README table)
- tmp/ deleted (contained unobfuscated originals)