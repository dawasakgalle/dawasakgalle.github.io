# දවසක් · ගාල්ල — dawasakgalle.com

ගාල්ල සහ දෙනියාය අවට Day Out කරන්න සුපිරි තැන්, Google Map පාරත් එක්කම.

## හෝටල් Day Out පැකේජයක් එකතු කරන හැටි

1. මේ repository එකේ `photos` folder එකට යන්න → **Add file → Upload files** → හෝටලයේ ඡායාරූපය upload කරන්න (උදා: `sunset-villa.jpg`). නමේ හිස්තැන් එපා.
2. `packages.json` file එක open කරලා ✏️ (Edit) ඔබන්න.
3. `[ ]` ඇතුළට පැකේජය මෙහෙම දාන්න. පැකේජ කිහිපයක් නම් එකිනෙක අතරට කොමාවක් (`,`) දාන්න:

```json
[
  {
    "name": "Sunset Villa Unawatuna",
    "area": "unawatuna",
    "price": "3500",
    "per": "p",
    "for": "f",
    "inc": "Pool, දිවා ආහාරය, සවස තේ",
    "phone": "0771234567",
    "photo": "sunset-villa.jpg",
    "added": 20261221
  }
]
```

4. **Commit changes** ඔබන්න. විනාඩි 1-2කින් website එකේ පේනවා.

### Fields

| Field | තේරුම | දාන්න පුළුවන් අගයන් |
|---|---|---|
| `name` | හෝටලයේ නම | ඕනෑම නමක් |
| `area` | ප්‍රදේශය | `galle`, `unawatuna`, `hikkaduwa`, `koggala`, `kosgoda`, `inland`, `deniyaya` |
| `price` | මිල (ඉලක්කම් විතරයි) | උදා: `3500` |
| `per` | මිල කාටද | `p` = එක් අයෙකුට, `c` = යුවළකට, `f` = පවුලකට |
| `for` | කාටද හොඳ | `b` = සියලු දෙනාටම, `f` = පවුලට, `c` = යුවළට, `s` = තනියම |
| `inc` | ඇතුළත් දේ | පෙළක් |
| `phone` | WhatsApp අංකය | උදා: `0771234567` |
| `photo` | `photos` folder එකේ ඡායාරූපයේ නම | උදා: `sunset-villa.jpg` (නැත්නම් `""`) |
| `added` | දිනය (අලුත් ඒවා උඩින් පේන්න) | උදා: `20261221` |

පැකේජයක් අයින් කරන්න: `packages.json` එකෙන් ඒ `{ ... }` කොටස මකලා commit කරන්න.

⚠️ JSON එකේ වැරැද්දක් (කොමාවක් අඩු/වැඩි) තිබුණොත් පැකේජ පේන්නේ නැහැ. එහෙම වුණොත් jsonlint.com එකේ paste කරලා බලන්න.
