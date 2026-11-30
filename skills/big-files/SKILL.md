---
name: big-files
description: Find the biggest individual files on a Linux machine and classify them - VM disk images, ISOs and AppImages, model weights, archives, media, logs - with last-access age, then recommend move, compress, sparsify or delete. Use on "find big files", "what's the largest stuff on my disk", "old ISOs", "VM images", or bigfiles rows from reclaim-scan.
---

# Big files

```bash
space-scan --only bigfiles --big 500 --json /tmp/big.json
sudo find / -xdev -type f -size +1G -printf '%s\t%TY-%Tm-%Td\t%p\n' 2>/dev/null | sort -rn | head -30   # outside $HOME
```

By kind:

| Kind | Typical action |
| --- | --- |
| installer (`.iso`, `.AppImage`, `.deb`, `.run`) | delete if the app is installed or re-downloadable; keep only the AppImage actually launched |
| vm-disk (`.qcow2`, `.vdi`, `.vmdk`, `.img`) | ask. Unused VM: delete with `virsh undefine --remove-all-storage <vm>`. Kept VM: `qemu-img convert -O qcow2 -c in out` to compact, or move to a NAS. |
| model (`.gguf`, `.safetensors`, `.pt`, `.onnx`) | delete if published on a hub; ask if it may be the only copy (fine-tune outputs in scratch dirs) |
| archive | delete if extracted next to it; otherwise ask |
| media | never delete; offer to move to NAS/cloud |
| log / core dump | delete, then fix what is writing it |

Same-content duplicates: `jdupes -rS <dir>` or `rmlint <dir>` (writes a review script; nothing is deleted
until it is run). Files on the same filesystem can be hardlinked (`jdupes -L`) instead of deleted.

Moving a file within the same filesystem frees nothing; move it to another disk or the network.
