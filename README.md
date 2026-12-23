# UNIT7000 CTF Write-ups

My write-ups for the UNIT7000 CTF (Zamboanga Cyber Defenders and Ethical Hackers Group). One Markdown file per challenge, sorted into a folder per category, with any solver script in a subfolder of the same name.

> **AI-ASSISTED WORKFLOW**  
> I led the triage, hands-on commands, and investigative pivots myself, using AI for **automation, solver script writing, and deep technical analysis.**

Honestly, I really enjoyed this event. There was a solid spread: web, forensics, crypto, reversing, a Boot2Root box, and some genuinely creative OSINT. Every challenge taught me something. A few of them fought back a lot harder than their labels suggested (my notes on those are at the bottom).

## ← All write-ups

| Challenge | Category | Difficulty | Status |
|---|---|---|---|
| [Gatekeeper](Boot2Root/gatekeeper.md) | Boot2Root / Command Injection | Medium | ✅ Solved |
| [Phalanx Cipher](Cryptography/phalanx-cipher.md) | Cryptography | Easy | ✅ Solved |
| [Whispers in the Wire](Forensics/whispers-in-the-wire.md) | Forensics | Hard | ✅ Solved |
| [Shield Metadata](Forensics/shield-metadata.md) | Forensics | Easy | ✅ Solved |
| [HEXtravaganza](Forensics/hextravaganza.md) | Forensics | Easy | ✅ Solved |
| [Field Notebook](OSINT/field-notebook.md) | OSINT | Hard | ✅ Solved |
| [Cards are for Nerds](OSINT/cards-are-for-nerds.md) | OSINT | Medium | ✅ Solved |
| [New Business Venture](OSINT/new-business-venture.md) | OSINT | Medium | ✅ Solved |
| [TheFounder](OSINT/thefounder.md) | OSINT | Easy | ✅ Solved |
| [To Print or Not to Print](reversing/to-print-or-not-to-print.md) | Reverse Engineering | Easy | ✅ Solved |
| [Fort Pilar Archive](Web/fort-pilar-archive.md) | Web | Easy | ✅ Solved |
| [Roster Leak](Web/roster-leak.md) | Web | Easy | ✅ Solved |
| [Vinta Dispatch](Web/vinta-dispatch.md) | Web | Easy | ✅ Solved |
| [Shield Wall](Web/shield-wall.md) | Web | Medium | ✅ Solved |

## Flags

**Boot2Root**
- Gatekeeper: `U7{shells_hide_in_strings_23cce00fc7}`

**Cryptography**
- Phalanx Cipher: `U7{short_keys_fall_35721d7ad7}`

**Forensics**
- Whispers in the Wire: `U7{dn5_15_n0t_ju5t_f0r_n4m35}`  (decoy: `U7{n1c3_try_but_n0}`)
- Shield Metadata: `U7{metadata_tells_all_1160d7d9ac}`
- HEXtravaganza: `U7{f4k3_3ncrypt10n_1s_n0t_r34l}`

**OSINT**
- Field Notebook: `U7{tinago_iligan}`
- Cards are for Nerds: `U7{ilovecards}`
- New Business Venture: `U7{28ARCTRADING_09461090951}`
- TheFounder: `hunt{p0w3r_b3l0ngs_2d_p30pl3_th4t_t4k3_it}`  (note: this one's prefix is `hunt{}`, not `U7{}`)

**Reverse Engineering**
- To Print or Not to Print: `U7{4ll_th3_w0rld5_4_st4g3}`

**Web**
- Fort Pilar Archive: `U7{filters_are_not_paths_56711f5363}`
- Roster Leak: `U7{authz_is_per_object_61b5d37df0}`
- Vinta Dispatch: `U7{never_trust_the_client_ba8c5c57f6}`
- Shield Wall: `U7{unsigned_means_untrusted_4adfb8645b}`

## My thoughts: the ones that fought back

**Field Notebook (OSINT): the hardest one for me.** This one was brutal. Each of the six lines was a *different* geocoding format (MGRS, a geohash, a Maidenhead locator, raw UTM, an Open Location Code, and an NMEA GPS sentence), so before I could even start I had to recognize all six and decode each one by hand in pure Python. That gave me six churches whose cities spell **TINAGO** ("hidden"). The real wall was the city part of the flag: I was convinced it meant "the city with a Barangay Tinago" and burned attempts on `tinago_naga` and `tinago_iloilo`, both wrong. It only clicked when I stopped treating *tinago* as a barangay and remembered **Tinago Falls**, literally "the hidden falls", which everyone ties to **Iligan City**. That's where `U7{tinago_iligan}` came from.

**TheFounder (OSINT): labeled "easy," but not for me.** It probably was easy for most people. I just made it hard on myself: I was overthinking the whole thing, trying to force my way to the flag without reading the hints, and I honestly barely knew anything about the founder's GitHub, which is exactly where the trail led. Once I stopped overcomplicating it, it fell. (The `hunt{}` prefix instead of `U7{}` also threw me off for a while.)

**Cards are for Nerds (OSINT): the fun one.** I actually enjoyed this. I had to sit down and search Magic: The Gathering cards on Scryfall, matching each cropped clue to its real card, then read the first letters. They spelled `ilovecards`. A nice change of pace.

**New Business Venture (OSINT): one of the hardest, and I almost had no clue.** It's labeled Medium, but it was one of the hardest challenges of the event for me. Here's why:
- The photo's GPS data was stripped, so the file itself gave me no location.
- The rickshaw from the challenge text wasn't in the picture at all, so I couldn't read the dealer off the photo.
- The vulcanizing shop sign that could have named the town was hidden behind the stall's signboard, and the stall was too small to be on Google Maps.
- The dealer (28 ARC Trading) has a branch in nearly every town in Zamboanga del Norte, each with its own number, so finding the dealer wasn't enough. I needed the exact town.

What finally worked was matching the towns where the JoLo stall chain operates against the towns with a 28 ARC branch. That left only Liloy and Dapitan, and the rural highway scene in the photo pointed to Liloy. Lots of dead ends before it came together.
