# Assets

Public files used by Justinker's projects. Everything here is visible to anyone.

Large downloads are not kept in the repository itself: they are attached to
[Releases](https://github.com/Justinker/Assets/releases). Each project has a folder here
with the lists its program reads, and its Releases are named after that folder:

| Folder | Releases |
| --- | --- |
| `ContactSheetJG/` | `ContactSheetJG-App-<version>` (the program), `ContactSheetJG-AI-<version>` (optional AI Tagger) |

## ContactSheetJG/

To get the program, download `ContactSheetJG-App-<version>-Full.zip` from the newest
`ContactSheetJG-App-` Release, unzip it anywhere and double-click `Contact Sheet JG.bat`
(Windows; nothing is installed).

- `releases.json`: the program versions. Contact Sheet JG reads it to offer updates.
- `ai-models.json`: the AI Tagger versions Contact Sheet JG offers (size, SHA-256
  checksums, and where each piece is). The program reads this list and downloads only
  from the `ContactSheetJG-AI-` Releases of this repository, checking every checksum
  before it unpacks anything.

New versions are built and published with `build/make_ai_pack.py` in the ContactSheet
repository. The models (SigLIP, RT-DETRv2) and libraries (onnxruntime, tokenizers) are
published under the Apache 2.0 and MIT licences; see `NOTICE.txt` inside each pack.

## Licences

Contact Sheet JG is (c) 2026 Justinker and free to use; see `LICENSE.txt` in the program.
The AI models and libraries in the AI Tagger releases belong to their respective owners
and are distributed under their own licences (Apache 2.0, MIT), listed in `NOTICE.txt`
inside each pack.
