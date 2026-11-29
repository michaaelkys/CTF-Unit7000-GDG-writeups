[← All write-ups](../README.md)

# 04. Shield Metadata (Forensics)

**Event:** UNIT7000 | **Category:** Forensics | **Difficulty:** easy | **Points:** <!-- TODO: points --> | **Date solved:** 2026-11-29

---

### Challenge Description
> The armoury's new shield emblem says more than it shows. The armoury published a new shield emblem. The picture is plain, but the file has something to say. Download `shield.png`.

```text
shield.png — 96x96 PNG, a plain orange-and-black striped shield
```

---

### Reconnaissance
The image itself is plain — just coloured stripes, nothing readable in the pixels:

![shield.png](04-shield-metadata/img/01-shield.png)

"The file has something to say" points away from the picture and toward the metadata, so I went straight to `exiftool`.

---

### Investigation

1. Dumped the metadata:
   ```bash
   exiftool shield.png
   ```
   Two custom fields stood out:
   ```text
   Author  : UNIT7000 Armoury
   Comment : VTd7bWV0YWRhdGFfdGVsbHNfYWxsXzExNjBkN2Q5YWN9
   ```
2. `Author` is just a label (decoy). The `Comment` value is Base64 — the character set fits and it starts `VTd7`, which is `U7{` once decoded.
3. Decoded it:
   ```bash
   echo 'VTd7bWV0YWRhdGFfdGVsbHNfYWxsXzExNjBkN2Q5YWN9' | base64 -d
   ```
   → the flag.

---

### Pivots & Dead Ends
- **Tried:** inspecting the image visually for hidden content → **Result:** a plain striped shield, nothing in the pixels → **Why it taught me:** "the file has something to say" is about the file's data, not the picture → **Pivot to:** `exiftool` metadata.
- **Tried:** reading the `Author` field as the answer → **Result:** "UNIT7000 Armoury", just a name → **Why it failed:** it's a plausible-looking decoy field → **Pivot to:** the `Comment` field, which held the Base64 payload.

---

### Flag
`U7{metadata_tells_all_1160d7d9ac}`

---

### Tools Used
- exiftool — dump PNG metadata fields
- base64 — decode the `Comment` value

---

### Key Takeaways
- On any image/document, run `exiftool` first — custom `Comment`/`Author`/`Description` fields are a classic hiding spot.
- Scan every field and compare its value to its name; a "Comment" full of Base64 (`VTd7…` = `U7{…`) is the tell, and a normal-looking `Author` can be a decoy.
- Recognise Base64 on sight so you don't waste time on stego when the data is sitting in plaintext metadata.
