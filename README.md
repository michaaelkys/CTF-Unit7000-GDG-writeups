# UNIT7000 CTF — Write-ups

My write-ups for the UNIT7000 CTF (Zamboanga Cyber Defenders and Ethical Hackers Group). One Markdown file per challenge, sorted into a folder per category, with any solver script in a subfolder of the same name.

Honestly, I really enjoyed this event. There was a solid spread — web, forensics, crypto, reversing, a boot2root box, and some genuinely creative OSINT — and every challenge taught me something. A few of them fought back a lot harder than their labels suggested (my notes on those are at the bottom).

## ← All write-ups

| # | Challenge | Category | Difficulty | Status |
|---|---|---|---|---|
| 1 | [Gatekeeper](Boot2boot/gatekeeper.md) | Boot2boot / Command Injection | Medium | ✅ Solved |
| 2 | [Phalanx Cipher](Cryptography/phalanx-cipher.md) | Cryptography | Easy | ✅ Solved |
| 3 | [Whispers in the Wire](Forensics/whispers-in-the-wire.md) | Forensics | Hard | ✅ Solved |
| 4 | [Shield Metadata](Forensics/shield-metadata.md) | Forensics | Easy | ✅ Solved |
| 5 | [HEXtravaganza](Forensics/hextravaganza.md) | Forensics | Easy | ✅ Solved |
| 6 | [Field Notebook](OSINT/field-notebook.md) | OSINT | Hard | ✅ Solved |
| 7 | [Cards are for Nerds](OSINT/cards-are-for-nerds.md) | OSINT | Medium | ✅ Solved |
| 8 | [New Business Venture](OSINT/new-business-venture.md) | OSINT | Medium | ✅ Solved |
| 9 | [TheFounder](OSINT/thefounder.md) | OSINT | Easy | ✅ Solved |
| 10 | [To Print or Not to Print](reversing/to-print-or-not-to-print.md) | Reverse Engineering | Easy | ✅ Solved |
| 11 | [Fort Pilar Archive](Web/fort-pilar-archive.md) | Web | Easy | ✅ Solved |
| 12 | [Roster Leak](Web/roster-leak.md) | Web | Easy | ✅ Solved |
| 13 | [Vinta Dispatch](Web/vinta-dispatch.md) | Web | Easy | ✅ Solved |
| 14 | [Shield Wall](Web/shield-wall.md) | Web | Medium | ✅ Solved |

## Flags

**Boot2boot**
- Gatekeeper — `U7{shells_hide_in_strings_23cce00fc7}`

**Cryptography**
- Phalanx Cipher — `U7{short_keys_fall_35721d7ad7}`

**Forensics**
- Whispers in the Wire — `U7{dn5_15_n0t_ju5t_f0r_n4m35}`  (decoy: `U7{n1c3_try_but_n0}`)
- Shield Metadata — `U7{metadata_tells_all_1160d7d9ac}`
- HEXtravaganza — `U7{f4k3_3ncrypt10n_1s_n0t_r34l}`

**OSINT**
- Field Notebook — `U7{tinago_iligan}`
- Cards are for Nerds — `U7{ilovecards}`
- New Business Venture — `U7{28ARCTRADING_09461090951}`
- TheFounder — `hunt{p0w3r_b3l0ngs_2d_p30pl3_th4t_t4k3_it}`  (note: this one's prefix is `hunt{}`, not `U7{}`)

**Reverse Engineering**
- To Print or Not to Print — `U7{4ll_th3_w0rld5_4_st4g3}`

**Web**
- Fort Pilar Archive — `U7{filters_are_not_paths_56711f5363}`
- Roster Leak — `U7{authz_is_per_object_61b5d37df0}`
- Vinta Dispatch — `U7{never_trust_the_client_ba8c5c57f6}`
- Shield Wall — `U7{unsigned_means_untrusted_4adfb8645b}`

## My thoughts — the ones that fought back

**Field Notebook (OSINT) — the hardest one for me.** This one was brutal. Each of the six lines was a *different* geocoding format — MGRS, a geohash, a Maidenhead locator, raw UTM, an Open Location Code, and an NMEA GPS sentence — so before I could even start I had to recognize all six and decode each one by hand in pure Python. That gave me six churches whose cities spell **TINAGO** ("hidden"). The real wall was the city part of the flag: I was convinced it meant "the city with a Barangay Tinago" and burned attempts on `tinago_naga` and `tinago_iloilo`, both wrong. It only clicked when I stopped treating *tinago* as a barangay and remembered **Tinago Falls** — literally "the hidden falls" — which everyone ties to **Iligan City**. That's where `U7{tinago_iligan}` came from.

**TheFounder (OSINT) — labeled "easy," but not for me.** It probably was easy for most people. I just made it hard on myself: I was overthinking the whole thing, trying to force my way to the flag without reading the hints, and I honestly barely knew anything about the founder's GitHub — which is exactly where the trail led. Once I stopped overcomplicating it, it fell. (The `hunt{}` prefix instead of `U7{}` also threw me off for a while.)

**Cards are for Nerds (OSINT) — the fun one.** I actually enjoyed this. I had to sit down and search Magic: The Gathering cards on Scryfall, matching each cropped clue to its real card, then read the first letters — they spelled `ilovecards`. A nice change of pace.

**New Business Venture (OSINT) — I almost had no clue.** This was hard for me too. All I had was a photo of a roadside chicken stall with the GPS stripped out, and I had to figure out that it geolocated to a town in Zamboanga del Norte, then find the tricycle dealer there and its phone number. Lots of dead ends before it finally came together.
