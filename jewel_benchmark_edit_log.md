# Edit log: jewel_benchmark.md

Purpose: a chronological, append-only record of every edit made to `jewel_benchmark.md` (Tibetan text of the Dam chos yid bzhin gyi nor bu thar pa rin po che'i rgyan, 21 chapters). Each entry states what was changed, by what rule, which lines were affected, and how the result was verified, precisely enough to reproduce or revert the edit.

Conventions
- Line and column numbers are 1-based, as shown in VS Code (`Ln`, `Col`), counted on the file state *before* the entry's edit unless stated otherwise.
- Columns count Unicode code points; all characters involved are in the BMP, so they equal VS Code's columns.
- Encoding UTF-8, line endings LF, no BOM. Sizes are in bytes.
- "Original" means `jewel_benchmark.md`, which is never modified in place. Each edit produces a new output file, and the log names it.

---

## Edit 001: remove stray Tibetan numerals

| Field | Value |
|---|---|
| Date / time | 2026-12-10, about 12:08 IST (UTC+05:30) |
| Requested by | Tenzin |
| Input | `jewel_benchmark.md` (967,624 bytes, 4,494 lines, 334,148 characters) |
| Output | `jewel_benchmark_clean.md` (967,549 bytes, 4,494 lines, 334,123 characters) |
| Operation | Delete every character in U+0F20 to U+0F29 (Tibetan digits ༠ to ༩) |
| Equivalent regex | `re.sub('[༠-༩]', '', text)` (replacement is the empty string) |
| Characters deleted | 25 (`༡` x16, `༢` x4, `༣` x2, `༤` x2, `༥` x1) |
| Lines changed | 18 of 4,494 |
| Net size change | -25 characters, -75 bytes (each Tibetan digit is 3 bytes in UTF-8) |

### Reason
The digits are most likely residual footnote or variant-reading markers from the source edition (the exact origin is not recorded in the file). No note text exists anywhere in the file, so the markers refer to nothing. They also interrupt the Tibetan text mid-sentence, for example on line 14: `དེ་གྲུབ་ནས་༡སངས་རྒྱས་ཀྱི་ཕྲིན་ལས་རྣམས་ཤེས་དགོས་པའོ། །`, where `༡` sits between `ནས་` and `སངས་རྒྱས`.

### Spacing rule
No whitespace was added or removed. A pre-check found that none of the 25 digits had a space directly before or after it (0 matches for space + digit and for digit + space), so a plain deletion leaves no gap and no double space. The count of double-space sequences is identical before and after (0 added), which preserves the intentional two-space line endings of verse lines.

### Example
```
line 3367  before: ཡང་དག་ཇི་བཞིན་༡ཡོངས་ཤེས་པ། །
line 3367  after : ཡང་དག་ཇི་བཞིན་ཡོངས་ཤེས་པ། །
```

### Affected positions (original coordinates, before deletion)
| # | Line | Col | Char | Code point |
|---|---|---|---|---|
| 1 | 14 | 172 | ༡ | U+0F21 |
| 2 | 91 | 220 | ༡ | U+0F21 |
| 3 | 255 | 254 | ༡ | U+0F21 |
| 4 | 594 | 23 | ༡ | U+0F21 |
| 5 | 683 | 7 | ༡ | U+0F21 |
| 6 | 804 | 578 | ༡ | U+0F21 |
| 7 | 804 | 1146 | ༢ | U+0F22 |
| 8 | 1706 | 68 | ༡ | U+0F21 |
| 9 | 1706 | 105 | ༢ | U+0F22 |
| 10 | 1971 | 494 | ༡ | U+0F21 |
| 11 | 1978 | 491 | ༡ | U+0F21 |
| 12 | 1991 | 782 | ༡ | U+0F21 |
| 13 | 3266 | 101 | ༡ | U+0F21 |
| 14 | 3266 | 163 | ༢ | U+0F22 |
| 15 | 3266 | 186 | ༣ | U+0F23 |
| 16 | 3266 | 216 | ༤ | U+0F24 |
| 17 | 3266 | 409 | ༥ | U+0F25 |
| 18 | 3367 | 15 | ༡ | U+0F21 |
| 19 | 3368 | 6 | ༢ | U+0F22 |
| 20 | 3368 | 21 | ༣ | U+0F23 |
| 21 | 3370 | 23 | ༤ | U+0F24 |
| 22 | 4111 | 1 | ༡ | U+0F21 |
| 23 | 4226 | 1046 | ༡ | U+0F21 |
| 24 | 4303 | 3198 | ༡ | U+0F21 |
| 25 | 4405 | 346 | ༡ | U+0F21 |

Note: where a line holds several digits (804, 1706, 3266, 3368), the columns refer to the original line; after the deletion of an earlier digit on the same line, later columns shift left by one for each digit removed before them.

Lines touched: 14, 91, 255, 594, 683, 804, 1706, 1971, 1978, 1991, 3266, 3367, 3368, 3370, 4111, 4226, 4303, 4405.

### Invariants (checked after the edit)
- Line count unchanged (4,494), so every line number outside the table is the same in both files.
- Only the 18 listed lines differ. All other lines are byte-identical.
- The only differences on those 18 lines are the 25 deleted digits.
- No character in U+0F20 to U+0F33 or any other Unicode numeric category remains in the output.
- Markdown marks (`###` x147, `**` colophons x21, `---` x21) and guillemets (`«` `»` x180 each) are untouched.

### Checksums (SHA-256)
- `jewel_benchmark.md`: `1b82c95aca7ddf7bcb58d72b1aa5bf70adae920c6fbd8c728dc358c0e01f7b1b`
- `jewel_benchmark_clean.md`: `30359cd42e33833412a423975ef5664637412f4e8fd9a02b62e6478ddf717428`

### Open point
Line 3266 contained five sequential numerals (`༡` to `༤` marking the ends of reasons ending in `ཕྱིར`, and `༥`). All were removed with the rest. If any were meaningful numbering and not note markers, they can be restored from the position table above.

### Revert
Re-insert each character from the position table at its original line and column, working left to right within a line and using the original columns. Or restore from `jewel_benchmark.md`, which is unchanged.

---

## Edit 002: remove trailing double-space line-break markers

| Field | Value |
|---|---|
| Date / time | 2026-12-10, about 12:30 IST (UTC+05:30) |
| Requested by | Tenzin |
| Input | `jewel_benchmark_clean.md` (output of Edit 001; 967,549 bytes) |
| Output | `jewel_benchmark_edit002.md` (964,067 bytes, 4,494 lines) |
| Operation | For every line that ends in exactly two spaces, delete those two trailing spaces |
| Equivalent regex | `re.sub(r'(?<=\S)  $', '', line)` applied per line (`^`/`$` anchored to each line; no flags other than per-line processing) |
| Lines changed | 1,741 of 4,494 |
| Characters deleted | 3,482 (2 per changed line) |
| Net size change | -3,482 bytes (ASCII spaces, 1 byte each) |

### Reason
In Markdown, two trailing spaces form a hard line break (`<br>`). They were added to the verse lines so that consecutive lines render separately. The text is being segmented, and the line break (LF) itself is the segment boundary, so the two trailing spaces carry no information for segmentation. Without them each verse line is still one separate line in the file, and the segments are unchanged. The text, when read as continuous unsegmented raw text, is the same.

### What was NOT changed
- Line count (4,494) and line numbering. Every line keeps its number.
- All text, shads, tshegs, headings (`###`), bold colophons (`**`), rules (`---`), and guillemets (`« »`).
- Blank lines and lines that already had no trailing spaces (2,753 lines).
- The file's final newline.

### Pre-checks
- Every line has either 0 or exactly 2 trailing spaces (none has 1, 3 or more).
- No whitespace-only line exists, so the operation cannot turn a non-empty line into an empty one.
- The 2 trailing spaces were preceded by a non-space character on every affected line.

### Rendering note
In a Markdown viewer such as Obsidian reading view, consecutive verse lines that previously showed as separate lines will now merge into one paragraph. In the editor and in any line-based processing they stay separate. This is the expected consequence of the edit.

### Verification
- Output differs from input on exactly 1,741 lines, and on each only by the 2 removed trailing spaces.
- Re-appending two spaces to the listed lines reproduces the input byte for byte (checked).
- Remaining lines with trailing spaces: 0.

### Checksums (SHA-256)
- `jewel_benchmark_clean.md`: `30359cd42e33833412a423975ef5664637412f4e8fd9a02b62e6478ddf717428`
- `jewel_benchmark_edit002.md`: `0c4d1c14d01e89f18815a61b0814700fd497a19f79b251dabc6d0696ad74f4b3`

### Affected lines (all 1,741, as line ranges; line numbers are identical in input and output)
```
3-5, 9-12, 18-23, 39-42, 46-49, 65-68, 76-80, 84-87, 103-106, 114-117, 121-125, 129-133, 137-139, 145-148, 172-175, 179-182, 186-189, 199-202, 206-209, 213-216, 224-225, 229-232, 248-251, 259-260, 264-267, 271-274, 278-281, 285-290, 296-299, 303-306, 310-311, 315-316, 320-323, 327-328, 348-351, 355-358, 372-375, 379-381, 389-391, 399-402, 410-413, 417-420, 424-425, 455-456, 478-483, 491-494, 498-501, 513-516, 520-521, 525-527, 547-550, 554-555, 559-562, 566-569, 573-576, 580-584, 588-589, 593-596, 600-603, 607-608, 612-613, 617-620, 624-625, 629-635, 639-642, 644-647, 651-654, 658-661, 665-668, 672-677, 681-684, 694-697, 701-703, 707-713, 725-726, 730-731, 735-737, 757-758, 762-763, 767-768, 772-775, 783-786, 790-793, 797-802, 806-809, 813-816, 820-821, 837-844, 848-851, 855-858, 862-863, 873-874, 886-889, 893-896, 906-907, 919-920, 924-925, 929-932, 940-942, 946-949, 953-956, 960-961, 977-980, 984-992, 1000-1003, 1007-1010, 1014-1017, 1025-1028, 1032-1035, 1039-1042, 1052-1055, 1059-1062, 1078-1079, 1083-1084, 1088-1091, 1095-1098, 1102-1105, 1109-1116, 1122-1125, 1133-1136, 1156-1159, 1171-1176, 1192-1196, 1200-1203, 1207-1210, 1214-1215, 1219-1222, 1234-1235, 1239-1240, 1244-1245, 1249-1252, 1260-1263, 1307-1310, 1322-1325, 1329-1330, 1334-1335, 1343-1346, 1366-1367, 1375-1382, 1394-1397, 1409-1412, 1416-1419, 1427-1430, 1446-1449, 1455-1458, 1466-1471, 1487-1490, 1502-1504, 1508-1515, 1523-1524, 1528-1531, 1535-1538, 1546-1549, 1553-1556, 1560-1567, 1571-1574, 1582-1585, 1589-1590, 1594-1601, 1605-1608, 1616-1619, 1623-1626, 1630-1633, 1641-1644, 1652-1656, 1660-1663, 1667-1670, 1678-1681, 1685-1688, 1692-1693, 1701-1704, 1708-1711, 1719-1720, 1724-1727, 1731-1734, 1738-1741, 1749-1754, 1758-1765, 1773-1776, 1786-1789, 1793-1796, 1800-1803, 1831-1832, 1840-1843, 1847-1854, 1862-1866, 1870-1877, 1881-1884, 1888-1889, 1893-1896, 1904-1907, 1921-1926, 1934-1937, 1945-1948, 1956-1957, 1961-1964, 1968-1969, 1973-1976, 1980-1981, 2001-2003, 2011-2015, 2019-2022, 2032-2035, 2043-2046, 2050-2051, 2059-2062, 2066-2069, 2077-2080, 2088-2091, 2099-2101, 2111-2116, 2124-2125, 2131-2133, 2137-2139, 2143-2145, 2149-2150, 2154-2157, 2185-2193, 2201-2204, 2212-2213, 2225-2227, 2231-2232, 2236-2239, 2243-2246, 2250-2251, 2255-2256, 2268-2271, 2279-2280, 2288-2291, 2295-2298, 2302-2304, 2308-2311, 2321-2326, 2330-2331, 2335-2336, 2340-2341, 2345-2346, 2350-2351, 2355-2356, 2360-2361, 2365-2366, 2370-2371, 2375-2378, 2390-2423, 2427-2434, 2438-2439, 2447-2450, 2454-2457, 2465-2466, 2470-2473, 2477-2478, 2482-2489, 2493-2496, 2504-2507, 2515-2518, 2522-2525, 2529-2532, 2566-2571, 2583-2586, 2590-2593, 2597-2598, 2602-2603, 2611-2614, 2622-2624, 2644-2647, 2651-2654, 2658-2661, 2665-2668, 2672-2675, 2679-2680, 2684-2689, 2693-2696, 2700-2701, 2709-2712, 2716-2719, 2735-2738, 2748-2753, 2761-2762, 2778-2780, 2796-2797, 2801-2802, 2806-2809, 2813-2816, 2820-2823, 2827-2834, 2846-2849, 2857-2860, 2864-2867, 2875-2878, 2882-2885, 2915-2920, 2924-2925, 2929-2932, 2940-2941, 2945-2946, 2962-2963, 2971-2974, 2978-2979, 2983-2985, 2989-2991, 2995-2996, 3000-3002, 3010-3011, 3015-3021, 3025-3027, 3031-3034, 3050-3057, 3069-3072, 3076-3078, 3082-3085, 3089-3091, 3107-3110, 3126-3129, 3139-3141, 3151-3154, 3158-3161, 3169-3170, 3172-3173, 3193-3194, 3202-3203, 3207-3209, 3215-3217, 3221-3222, 3226-3229, 3233-3234, 3238-3239, 3243-3245, 3249-3252, 3260-3264, 3268-3271, 3279-3291, 3299-3302, 3306-3307, 3319-3320, 3324-3327, 3331-3332, 3336-3337, 3345-3346, 3350-3351, 3355-3356, 3360-3363, 3367-3368, 3376-3380, 3388-3390, 3396-3397, 3401-3402, 3406-3407, 3411-3414, 3426-3429, 3433-3436, 3444-3447, 3451-3452, 3456-3459, 3463-3465, 3469-3472, 3476-3481, 3485-3486, 3490-3492, 3496-3502, 3506-3507, 3515-3516, 3520-3523, 3531-3532, 3536-3538, 3542-3545, 3549-3552, 3556-3557, 3569-3571, 3583-3588, 3592-3596, 3612-3617, 3621-3624, 3628-3632, 3636-3639, 3643-3644, 3652-3655, 3659-3670, 3674-3677, 3681-3684, 3688-3691, 3695-3698, 3710-3713, 3717-3719, 3723-3726, 3730-3734, 3738-3739, 3747-3748, 3752-3753, 3759-3761, 3771-3774, 3808-3811, 3849-3852, 3860-3861, 3901-3902, 3914-3915, 3919-3920, 3928-3930, 3934-3935, 3939-3940, 3956-3957, 3961-3964, 3968-3969, 3981-3983, 3987-3990, 3994-3995, 4003-4006, 4010-4013, 4017-4018, 4026-4029, 4033-4034, 4046-4049, 4053-4054, 4058-4059, 4067-4070, 4074-4075, 4079-4080, 4092-4095, 4099-4100, 4108-4109, 4117-4120, 4124-4127, 4145-4148, 4154-4155, 4167-4170, 4174-4177, 4181-4183, 4185-4187, 4191-4194, 4198-4201, 4205-4206, 4210-4215, 4219-4224, 4232-4233, 4237-4240, 4248-4251, 4259-4262, 4266-4267, 4277-4278, 4292-4293, 4305-4308, 4312-4313, 4317-4320, 4324-4327, 4331-4334, 4338-4350, 4354-4355, 4359-4362, 4366-4367, 4371-4372, 4382-4385, 4389-4392, 4400-4403, 4407-4414, 4418-4421, 4429-4432, 4436-4439, 4443-4450, 4454-4456, 4458-4462, 4466-4469, 4473-4480, 4490-4494
```

### Revert
Either use `jewel_benchmark_clean.md`, which is unchanged and is the exact state before this edit, or append two spaces (`"  "`) to the end of every line listed above. In Python: `lines[n-1] += "  "` for each n in the listed ranges. The result matches the SHA-256 of `jewel_benchmark_clean.md` above.

---

## Edit 003: normalise `སྡོམ་ནི།` (summary-verse introducer) blocks

| Field | Value |
|---|---|
| Date / time | 2026-12-10, about 13:30 IST (UTC+05:30) |
| Requested by | Tenzin |
| Input | `jewel_benchmark_edit002.md` (964,067 bytes, 4,494 lines) |
| Output | `jewel_benchmark_edit003.md` (964,061 bytes, 4,498 lines) |
| Lines | 4,494 to 4,498 (net +4) |
| Headings (`###`) | 147 to 145 (two stand-alone `### སྡོམ་ནི།` headings removed) |
| Occurrences of `སྡོམ་ནི།` | 26 before, 26 after (none lost) |

### Rule applied
`སྡོམ་ནི།` introduces a summary verse. It must never be a heading or part of a heading. It is valid in exactly two forms, followed by a blank line and then the verse:
- **Form A (inline):** at the end of a prose line, e.g. `…ཇི་ལྟ་བུ་ཞེ་ན། སྡོམ་ནི།`
- **Form B (own line):** on a line by itself: `སྡོམ་ནི།`

### Changes
Type M: a stand-alone `### སྡོམ་ནི།` heading was merged onto the end of the preceding prose line (Form A). The heading line and the blank line before it were deleted.
Type S: a heading that ended in ` སྡོམ་ནི།` was split. The heading keeps its text without the trailing ` སྡོམ་ནི།`, and `སྡོམ་ནི།` goes on its own line (Form B), with a blank line before and after it, followed by the verse.

| # | Type | Input lines | Output lines | Result |
|---|---|---|---|---|
| 1 | M | 141 (prose), 142 (blank), 143 (`### སྡོམ་ནི།`) | 141 | `…ཇི་ལྟ་བུ་ཞེ་ན། སྡོམ་ནི།` |
| 2 | M | 1167 (prose), 1168 (blank), 1169 (`### སྡོམ་ནི།`) | 1165 | `…བཤད་པར་བྱ་སྟེ། སྡོམ་ནི།` |
| 3 | S | 2030 | 2026 (heading), 2028 (`སྡོམ་ནི།`) | heading now ends `…རྣམ་པར་གཞག་པ་ལ།` |
| 4 | S | 2109 | 2107 (heading), 2109 (`སྡོམ་ནི།`) | heading now ends `…སྦྱིན་པའི་ཕ་རོལ་ཏུ་ཕྱིན་པ་ལ།` |
| 5 | S | 2564 | 2564 (heading), 2566 (`སྡོམ་ནི།`) | heading now `### ༈ བཟོད་པའི་ཕ་རོལ་ཏུ་ཕྱིན་པ་ལ།` |
| 6 | S | 3137 | 3139 (heading), 3141 (`སྡོམ་ནི།`) | heading now `### ༈ ཤེས་རབ་ཀྱི་ཕ་རོལ་ཏུ་ཕྱིན་པ་ལ།` |

In #1 and #2, one space separates the shad from `སྡོམ་ནི།`, as in the other inline cases.

### Left unchanged
- **18 inline (Form A) instances:** input lines 7, 63, 197, 370, 476, 496, 692, 927, 1057, 1217, 2017, 2319, 2746, 2913, 3769, 3806, 4143, 4380.
- **1 own-line (Form B) instance:** input line 1919.
- **Open, not changed:** input line 1120 (output line 1118), `### སྙིང་རྗེ་ལ་སྡོམ་ནི།`. Pending a check against the main text to decide whether it is a genuine heading.
- All text outside the six edit sites is byte-identical to the input.

### Verification
- Every one of the 26 occurrences is at the end of its line, is followed by a blank line and a verse line, and (except line 1118, pending) is not in a heading.
- Re-applying the inverse of the six changes to the output reproduces `jewel_benchmark_edit002.md` byte for byte (checked).
- Line-number shift (output line minus input line): input lines 1 to 141: 0; 144 to 1166: -2; 1170 to 2029: -4; 2032 to 2108: -2; 2111 to 2563: 0; 2566 to 3136: +2; 3139 to end: +4.

### Checksums (SHA-256)
- `jewel_benchmark_edit002.md`: `0c4d1c14d01e89f18815a61b0814700fd497a19f79b251dabc6d0696ad74f4b3`
- `jewel_benchmark_edit003.md`: `13c11c81334f6fd8daa024af271629bc730200a1e047c06f83311af1aeb9f5ba`

### Revert
Use `jewel_benchmark_edit002.md`, which is unchanged. Or, working in output line numbers from the bottom up:
- Splits (#3 to #6): let H be the heading line (3139, 2564, 2107, 2026). Append ` སྡོམ་ནི།` to line H, then delete the two lines H+2 (`སྡོམ་ནི།`) and H+3 (blank). Line H+1 stays as the blank between heading and verse.
- Merges (#1, #2): let P be line 1165, then 141. Remove the trailing ` སྡོམ་ནི།` from line P, then insert after P the two lines (blank, `### སྡོམ་ནི།`) before the existing blank line.

---

## Edit 004: remove stray spaces and tshegs in "space + tsheg" sequences

| Field | Value |
|---|---|
| Date / time | 2026-12-10, about 14:50 IST (UTC+05:30) |
| Requested by | Tenzin |
| Input | `jewel_benchmark_edit003.md` (964,061 bytes, 4,498 lines) |
| Output | `jewel_benchmark_edit004.md` (964,047 bytes, 4,498 lines) |
| Detection pattern | A whitespace character immediately followed by a tsheg: regex `\s\u0F0B` (10 matches on 7 lines) |
| Characters deleted | 10 (8 spaces, 2 tshegs), net 14 bytes (1 byte per space, 3 bytes per tsheg) |
| Lines changed | 7 of 4,498 (59, 209, 225, 1144, 1780, 2073, 2477) |

### Rule applied
- **Type A (8 matches):** the match is preceded by a syllable character (not a shad). Delete the space, so the tsheg joins the syllable before it. Example: `མགོན ་པོ` becomes `མགོན་པོ`.
- **Type B (2 matches):** the match is preceded by a shad (`།`). Keep the space and delete the stray tsheg. Example: `བསྐྱེད། ་སེམས་ཅན` becomes `བསྐྱེད། སེམས་ཅན`. (The request described this as deleting the space, but the example result shows the space kept and the tsheg removed. The example result was followed.)

### Changes (columns refer to the input file; the column is that of the deleted character)
| # | Line | Col | Type | Deleted | Before | After |
|---|---|---|---|---|---|---|
| 1 | 59 | 101 | A | space U+0020 | `ི་དབྱེ་བ་མདེ ་པས་ན་ཡང་། ས` | `ི་དབྱེ་བ་མདེ་པས་ན་ཡང་། ས` |
| 2 | 209 | 611 | A | space U+0020 | `འབད་པ་མི་ཁམོ ་པས་སོ། །དེ་` | `འབད་པ་མི་ཁམོ་པས་སོ། །དེ་` |
| 3 | 225 | 74 | A | space U+0020 | `པ་དང་བུད་མེད ་ཀྱི་དབང་པོ་` | `པ་དང་བུད་མེད་ཀྱི་དབང་པོ་` |
| 4 | 225 | 487 | A | space U+0020 | `། དམ་པའི་ཆོས ་བསྟན་པ་དང་།` | `། དམ་པའི་ཆོས་བསྟན་པ་དང་།` |
| 5 | 225 | 771 | A | space U+0020 | `། །ཅིའི་ཕྱིར ་དེ་ལ་རིན་པོ` | `། །ཅིའི་ཕྱིར་དེ་ལ་རིན་པོ` |
| 6 | 1144 | 459 | A | space U+0020 | `་ན་བཀྲེས་ཤིང ་སྐོམ་པས་ནི་` | `་ན་བཀྲེས་ཤིང་སྐོམ་པས་ནི་` |
| 7 | 1780 | 261 | B | tsheg U+0F0B | `ོ་བ་བསྐྱེད། ་སེམས་ཅན་ལ་སྙ` | `ོ་བ་བསྐྱེད། སེམས་ཅན་ལ་སྙ` |
| 8 | 1780 | 340 | B | tsheg U+0F0B | `ད་པ་བསྐྱེད། ་བླ་མ་ལ་གུས་པ` | `ད་པ་བསྐྱེད། བླ་མ་ལ་གུས་པ` |
| 9 | 2073 | 57 | A | space U+0020 | `འཐོབ་པར་བྱེད ་པས་ན་ཚུལ་ཁྲ` | `འཐོབ་པར་བྱེད་པས་ན་ཚུལ་ཁྲ` |
| 10 | 2477 | 5 | A | space U+0020 | `མགོན ་པོ་མྱ་ངན་འད` | `མགོན་པོ་མྱ་ངན་འད` |

### What was NOT changed
- Line count, all other lines (4,491 lines are byte-identical) and all other characters on the 7 changed lines.
- Two related findings were left for separate steps: line 225 has a double tsheg (`གླེན་་པ`, still open) and line 3223 has a tsheg followed by a space (fixed in Edit 005).
- Possible spelling issues noticed, not changed: `མདེ་པ` (line 59) and `མི་ཁམོ་པ` (line 209).

### Verification
- Remaining whitespace + tsheg matches in the output: 0.
- The output differs from the input on exactly 7 lines, and only by the 10 deleted characters.
- Re-inserting the deleted characters at the recorded positions (right to left within each line) reproduces `jewel_benchmark_edit003.md` byte for byte (checked).

### Checksums (SHA-256)
- `jewel_benchmark_edit003.md`: `13c11c81334f6fd8daa024af271629bc730200a1e047c06f83311af1aeb9f5ba`
- `jewel_benchmark_edit004.md`: `b72f55d8da7367989e21b02fd702340326f7386fe12fd4a25d6ad66a6d6a836f`

### Revert
Use `jewel_benchmark_edit003.md`, which is unchanged. Or, per line, working from the highest column to the lowest, insert the deleted character (space for type A, tsheg for type B) at the input column listed. For type A the character goes at that column. For type B the tsheg goes at that column, right after the space.

---

## Edit 005: remove the space after a tsheg (line 3223)

| Field | Value |
|---|---|
| Date / time | 2026-12-10, about 15:00 IST (UTC+05:30) |
| Requested by | Tenzin |
| Input | `jewel_benchmark_edit004.md` (964,047 bytes, 4,498 lines) |
| Output | `jewel_benchmark_edit005.md` (964,046 bytes, 4,498 lines) |
| Detection pattern | A tsheg immediately followed by a space: regex `\u0F0B ` (1 match in the whole file) |
| Characters deleted | 1 (a space, U+0020), net 1 byte |
| Lines changed | 1 of 4,498 (line 3223) |

### Rule applied
A tsheg must not be followed by a space inside running text. The space after the tsheg was deleted and the tsheg was kept, so the two syllables are joined by a normal tsheg.

### Change (column refers to the input file; the column is that of the deleted space)
| Line | Col | Deleted | Before | After |
|---|---|---|---|---|
| 3223 | 451 | space U+0020 | `་ནམ་མི་བྱེད་དགུ་བྱེད་རིག་ རིག་གྱུ་གྱུ་པོ་འདི་` | `་ནམ་མི་བྱེད་དགུ་བྱེད་རིག་རིག་གྱུ་གྱུ་པོ་འདི་` |

### Note for review
After the fix the passage reads `…བྱེད་རིག་རིག་གྱུ་གྱུ་པོ་འདི་ཡིན་ནོ།`, where `རིག` is repeated. The repetition may be intentional (a quoted phrase) or a copy error in the source. It was not altered.

### What was NOT changed
- Line count and all other lines (4,497 lines are byte-identical). All other characters on line 3223.
- The double tsheg on line 225 (`གླེན་་པ`) was fixed later, in Edit 006.

### Verification
- Remaining tsheg + space sequences in the output: 0.
- The output differs from the input on exactly 1 line, only by the deleted space.
- Re-inserting the space at the recorded position reproduces `jewel_benchmark_edit004.md` byte for byte (checked).

### Checksums (SHA-256)
- `jewel_benchmark_edit004.md`: `b72f55d8da7367989e21b02fd702340326f7386fe12fd4a25d6ad66a6d6a836f`
- `jewel_benchmark_edit005.md`: `28f0cdd7ec0c5ad0268e9afafae1ee51eacb42028cd0e8d9231b64e4e80d44ec`

### Revert
Use `jewel_benchmark_edit004.md`, which is unchanged. Or insert a space at line 3223, column 451, directly after the tsheg.

---

## Edit 006: collapse a double tsheg to a single tsheg (line 225)

| Field | Value |
|---|---|
| Date / time | 2026-12-10, about 15:05 IST (UTC+05:30) |
| Requested by | Tenzin |
| Input | `jewel_benchmark_edit005.md` (964,046 bytes, 4,498 lines) |
| Output | `jewel_benchmark_edit006.md` (964,043 bytes, 4,498 lines) |
| Detection pattern | Two or more consecutive tshegs: regex `\u0F0B{2,}` (1 match in the whole file) |
| Characters deleted | 1 (a tsheg, U+0F0B), net 3 bytes |
| Lines changed | 1 of 4,498 (line 225) |

### Rule applied
A run of two tshegs is reduced to one. One tsheg was deleted and the other kept.

### Change (column refers to the input file; the column is that of the first tsheg of the pair)
| Line | Col | Deleted | Before | After |
|---|---|---|---|---|
| 225 | 196 | tsheg U+0F0B | `ང་བ་ནི། གླེན་་པ་དང་ལྐུགས་པ` | `ང་བ་ནི། གླེན་པ་དང་ལྐུགས་པ` |

### What was NOT changed
- Line count and all other lines (4,497 lines are byte-identical). All other characters on line 225.
- Other checks run on the input: no tsheg + space + tsheg sequences, no whitespace + tsheg, no shad + tsheg remain anywhere in the file.

### Verification
- Remaining double tshegs in the output: 0.
- The output differs from the input on exactly 1 line, only by the deleted tsheg.
- Re-inserting the tsheg at the recorded position reproduces `jewel_benchmark_edit005.md` byte for byte (checked).

### Checksums (SHA-256)
- `jewel_benchmark_edit005.md`: `28f0cdd7ec0c5ad0268e9afafae1ee51eacb42028cd0e8d9231b64e4e80d44ec`
- `jewel_benchmark_edit006.md`: `77024460fb1e685cc193ffa56eb4c59a310cf07669300250c1764a2b395bbc20`

### Revert
Use `jewel_benchmark_edit005.md`, which is unchanged. Or insert one tsheg (U+0F0B) at line 225, column 196.

---

## Edit 007: remove a stray curly bracket pair and an extra word in a citation (lines 2183 and 2195)

| Field | Value |
|---|---|
| Date / time | 2026-12-10, about 16:10 IST (UTC+05:30) |
| Requested by | Tenzin |
| Input | `jewel_benchmark_edit006.md` (964,043 bytes, 4,498 lines) |
| Output | `jewel_benchmark_edit007.md` (964,024 bytes, 4,498 lines) |
| Detection | Literal search for U+0F3C `༼` (1 match in the file) and U+0F3D `༽` (1 match in the file) |
| Characters deleted | 7 in total: 6 on line 2183 (`དུག`, tsheg, `༼`, space) and 1 on line 2195 (`༽`) |
| Lines changed | 2 of 4,498 (lines 2183 and 2195) |

### Rule applied
`༼ ༽` are not Tibetan source-text punctuation and no other citation in the text uses them. The brackets are removed. On line 2183 the extra word `དུག་` and the space after the bracket were removed with them, so the citation source reads `བྱང་ཆུབ་སེམས་དཔས་རིན་ཆེན་ཕྲེང་བ་ལས།` (Bodhisattva ... Ratnāvalī), as given by Tenzin.

### Changes (columns refer to the input file)
| Line | Col | Deleted | Before | After |
|---|---|---|---|---|
| 2183 | end of line, before `རིན་ཆེན་ཕྲེང་བ་ལས།` | `དུག་༼ ` (6 characters, one occurrence) | `བྱང་ཆུབ་སེམས་དཔས་དུག་༼ རིན་ཆེན་ཕྲེང་བ་ལས།` | `བྱང་ཆུབ་སེམས་དཔས་རིན་ཆེན་ཕྲེང་བ་ལས།` |
| 2195 | start of line, after `ཞེས་གསུངས་སོ། །` | `༽` U+0F3D | `ཞེས་གསུངས་སོ། །༽དང་མེ་དང་མཚོན་ཆ` | `ཞེས་གསུངས་སོ། །དང་མེ་དང་མཚོན་ཆ` |

### What was NOT changed
- The other 4,496 lines are byte-identical. Line count unchanged.
- The line 2195 change is an inference: `༽` was the closing bracket of the pair opened on line 2183, so it was removed with it. This was not stated explicitly by Tenzin.
- OPEN ITEM: the sentence on line 2195 now begins `དང་མེ་དང་མཚོན་ཆ…` with no word governing it. `དུག` ("poison") may belong directly before `དང་མེ་` (i.e. `དུག་དང་མེ་དང་མཚོན་ཆ`), since the verse on lines 2185-2194 begins with `གང་ལ་དུག་ནི་ཕན་གྱུར་ན། །`. Not changed. To be checked against the Adarsha.org text.

### Verification
- Remaining `༼` and `༽` in the output: 0 and 0.
- The output differs from the input on exactly 2 lines, only by the deleted characters.
- Re-inserting the deleted strings at the recorded positions reproduces `jewel_benchmark_edit006.md` byte for byte (checked).

### Checksums (SHA-256)
- `jewel_benchmark_edit006.md`: `77024460fb1e685cc193ffa56eb4c59a310cf07669300250c1764a2b395bbc20`
- `jewel_benchmark_edit007.md`: `30a51a16fc769d850c2ffcd833781fe8230762d4af1e66401d4bb365bf7b49df`

### Revert
Use `jewel_benchmark_edit006.md`, which is unchanged. Or re-insert `དུག་༼ ` on line 2183 before `རིན་ཆེན་ཕྲེང་བ་ལས` and `༽` on line 2195 after `ཞེས་གསུངས་སོ། །`.

---

## Edit 008: restore the missing word `དུག་` at the start of the sentence on line 2195

| Field | Value |
|---|---|
| Date / time | 2026-12-10, about 16:20 IST (UTC+05:30) |
| Requested by | Tenzin |
| Input | `jewel_benchmark_edit007.md` (964,024 bytes, 4,498 lines) |
| Output | `jewel_benchmark_edit008.md` (964,036 bytes, 4,498 lines) |
| Operation | Insert the string `དུག་` (U+0F51 U+0F74 U+0F42 U+0F0B, 4 characters, 12 bytes) |
| Lines changed | 1 of 4,498 (line 2195) |

### Reason
This resolves the open item of Edit 007. Edit 007 removed `༼ … ༽` and the extra `དུག་` from line 2183 (the citation source). The word `དུག` belongs to the sentence on line 2195: `དུག་དང་མེ་དང་མཚོན་ཆ་ལ་སོགས་པ།` ("poison, fire, weapons and so on"), which follows the verse on lines 2185-2194. Confirmed by Tenzin.

### Change
| Line | Col | Inserted | Before | After |
|---|---|---|---|---|
| 2195 | 16 (directly after the shad-space-shad `། །` that ends `ཞེས་གསུངས་སོ། །`; the 4 characters occupy columns 16-19) | `དུག་` | `ཞེས་གསུངས་སོ། །དང་མེ་དང་མཚོན་ཆ་ལ་སོགས་པ།` | `ཞེས་གསུངས་སོ། །དུག་དང་མེ་དང་མཚོན་ཆ་ལ་སོགས་པ།` |

### What was NOT changed
- The other 4,497 lines are byte-identical. Line count unchanged. The rest of line 2195 is unchanged.

### Verification
- The output differs from the input on exactly 1 line, only by the inserted `དུག་`.
- Deleting the inserted string at the recorded position reproduces `jewel_benchmark_edit007.md` byte for byte (checked).

### Checksums (SHA-256)
- `jewel_benchmark_edit007.md`: `30a51a16fc769d850c2ffcd833781fe8230762d4af1e66401d4bb365bf7b49df`
- `jewel_benchmark_edit008.md`: `fde2db56b9ff10eb6816c067d2355362b7f38c892b1118e55d16d6d94fe3bada`

### Revert
Use `jewel_benchmark_edit007.md`, which is unchanged. Or delete `དུག་` at line 2195, columns 16-19.

---

## Rule note (no file change): single shad after ག, ཀ, ཤ carrying a vowel sign

Stated by Tenzin on 2026-12-10, extending the earlier shad rule. The single shad (ཆིག་ཤད) is used when the last syllable ends in the letter ག, ཀ or ཤ, **including when that letter carries one of the vowel signs ི ུ ེ ོ** (for example གི, གུ, གེ, གོ). Such syllables take a single shad, not a double shad. This is consistent with the spacing review of Edit 002 follow-up: all 93 spaces before a single shad in `jewel_benchmark_edit006.md` follow ག or ཤ, with or without a vowel sign. Programmers should treat "last base letter ∈ {ག, ཀ, ཤ}" as the test, ignoring any vowel sign U+0F72 (ི), U+0F74 (ུ), U+0F7A (ེ) or U+0F7C (ོ) written after it.

---

## Rule note, pending tech-team consent (no file change): shad rules for text that is not ཚིགས་བཅད། or རྫོགས་ཚིག

Stated by Tenzin on 2026-12-10, about 16:35 IST. **Status: NOT applied. No change is to be made to the document until Tenzin has discussed this with the tech team and mutual consent is reached.** A reminder was set for 2026-12-11, 10:00 IST.

### Rules already covered (verse: ཚིགས་བཅད། and རྫོགས་ཚིག)
- The line ends in a double shad `། །`.
- If the last syllable ends in the letter ག, ཀ or ཤ (including with a vowel sign ི ུ ེ ོ), it takes **one** shad, written after a space (a single shad instead of the double).

### New rule (all other sentences, i.e. not ཚིགས་བཅད། and not རྫོགས་ཚིག)
- Such a sentence must end in a **single** shad `།`.
- If the last syllable ends in ག, ཀ or ཤ, it takes **no shad at all** (in the verse rule it takes one where two are due; here it takes none where one is due).

### Extra rule on shad placement
- A shad comes either directly after the final letter or after a single space.
- Exception, the letter ང: it is written `ང་།` or `ང་། །`.

### Points to confirm with the tech team (not resolved)
- Exact meaning and scope of "རྫོགས་ཚིག" in this document, and how a program tells such a line from other sentences.
- Whether the ང exception means the shad follows a tsheg (`ང་།`), and where `ང་། །` (shad, space, shad) is allowed.
- The effect on existing text: the Edit 002 and later spacing checks assumed a single shad after ག/ཤ is correct only for verse.

---

## Rule note, addendum to the pending shad rules (no file change)

Stated by Tenzin on 2026-12-10, about 16:45 IST. **Status: NOT applied; still pending tech-team consent** (same condition as the previous rule note). This addendum answers two of the three open points listed there.

### 1. Defining the རྫོགས་ཚིག (sentence-closing particle) for a program
- A རྫོགས་ཚིག་ཕྲད། is one of 11 particles: གོ, ངོ, དོ, ནོ, བོ, མོ, འོ, རོ, ལོ, སོ, ཏོ.
- It is written directly after the last letter of the preceding word, with no space (examples: ཡག་གོ, སོང་ངོ, རེད་དོ, ཡིན་ནོ).
- It mostly comes at the end of a sentence; there it takes a double shad (the verse rule above applies, with the single-shad exception for ག, ཀ, ཤ).
- It can also occur in the middle of a sentence. Then it takes **no shad**. Example: `ང་བོད་པ་ཡིན་ནོ་ཞེས་ཟེར་བ་ཡིན།` (the mid-sentence `ནོ་` has no shad; only the sentence end has one).
- Consequence for a program: the particle alone does not decide the shad. Position decides it: sentence-final means shad(s), mid-sentence means none. A particle followed by `་` and more text is mid-sentence.

### 2. The ང rule
- Whenever ང is the last letter of a sentence, the sentence ends in `ང་།` (single shad) or `ང་། །` (double shad), depending on the sentence type. The tsheg is kept between ང and the shad.
- ང is never followed directly by the shad in the form `ང།`.

### Still open
- Whether the same applies to a syllable that merely contains ང with a vowel sign or suffix (not stated).
- The effect on existing text, to be checked once the rules are agreed.

---

## Terminology note (no file change): content types established so far

Agreed with Tenzin on 2026-12-11. The list is open: new types and sub-divisions of the current ones may be added.

| Tibetan | English term | Notes |
|---|---|---|
| ཚིགས་བཅད། | Verse | Metered, mostly 4-line stanzas |
| ཚིགས་ལྷུག | Prose | Anything not metered |
| ལུང་། | Scriptural citation | Verse or prose; reported speech counts as ལུང་ for now |
| ཡིག་ཆུང་། | Interlinear note | Instruction about the adjacent line or passage |
| ས་བཅད། | Outline heading | Marked `###` in the file |
| གཞུང་གི་རྩ་ཚིག | Root text | Whether it is verse only in this document is undecided |
| འགྲེལ་བཤད། | Explanation (author's own passage) | A segment type: the author's own words, not a citation and not root text. Analogies and examples belong here |
| མཆོད་བརྗོད། | Opening homage | |
| བསྔོ་བ། | Dedication | Includes the final colophon and the Sanskrit auspicious formula |

Further decisions:
- འགྲེལ་པ། (Commentary) describes a whole work, which may contain both root text and commentary. It is not used as a segment type.
- ལེའུ་རྫོགས་མཚམས། (chapter closing) is not a separate type. It is a closing marker (ཕྲད།). When present it is a cue that a line break or shad is possible, never an automatic trigger. The line itself is labelled by what it is, normally འགྲེལ་བཤད།.
- རྫོགས་ཚིག་ཕྲད། (sentence-final particle): see the pending shad rules above.

---

## Record (no file change): ས་བཅད། status report saved in the vault

On 2026-12-11 Tenzin asked for the ས་བཅད། review to be kept in the vault. It is saved as `sabcad_status_report.md` in this folder. It reviews `jewel_benchmark_edit008.md` (read-only; the document was not changed). Tenzin will check the points in it and confirm.

Scope set by Tenzin: the current concern is that segments, especially ས་བཅད།, ལུང་། and རྩ་བ། (root text), are properly separated by line breaks. The depth or level of each ས་བཅད། is not a concern for now.

Points raised in the report, all awaiting Tenzin's confirmation:
1. Line 150: heading `### སྟེ དེ་ལ་རིགས་ཀྱི་དབྱེ་བ་ནི་གཉིས་ཏེ།` starts with `སྟེ`, which belongs to `ཞེས་པ་` on line 148.
2. Stacked headings at lines 1776/1778 and 3831/3833.
3. Chapter-opening `༈` lines are headings in chapters 9, 11, 12, 14 and 17 but plain lines in chapters 13, 15, 16 and 19.
4. 19 multi-sentence headings (9 longer than 100 characters).
5. Missing headings for the 7 topics of the སྡོམ་ནི། verse in chapters 12 to 17, and long stretches without headings (chapter 17, lines 3202 to 3770).
6. Open item: `### སྙིང་རྗེ་ལ་སྡོམ་ནི།` (line 1118) still to be checked against the main text.
7. Line breaks: 502 lines begin with a citation-closing marker followed by more text on the same line (see the addendum in the report).

---

## Record (manual changes by Tenzin, not by Claude): corrections made directly in `jewel_benchmark_edit008.md`

On 2026-12-11 Tenzin corrected `jewel_benchmark_edit008.md` by hand, in the file itself (no new output file). The file is now 964,066 bytes and 4,506 lines (it was 964,036 bytes and 4,499 lines as produced by Edit 008). Its SHA-256 no longer matches the Edit 008 checksum above. The differences were found by a line comparison against the Edit 008 output; every line not listed below is unchanged, apart from line numbers shifting.

| Edit 008 line | Change |
|---|---|
| 148 | `ཞེས་པ་` became `ཞེས་པ་སྟེ། ` (with a trailing space) |
| 150 | `### སྟེ དེ་ལ་རིགས་ཀྱི་དབྱེ་བ་ནི་གཉིས་ཏེ།` became `### དེ་ལ་རིགས་ཀྱི་དབྱེ་བ་ནི་གཉིས་ཏེ།` (the `སྟེ ` was removed) |
| 1811 | The heading was split into `### …རྗེས་སོ། །`, `### དང་པོ་ལ་བཅུ་སྟེ། `, one text line (`གསོལ་བ་གདབ་པ་དང་། …`) and `### དངོས་གཞི་ནི།` |
| 1819 | The heading was split into `### བྱང་ཆུབ་ཏུ་སེམས་བསྐྱེད་པའི་ཕན་ཡོན་གཉིས་ཏེ། …འོ། །` and `### དང་པོ་ལ་གཉིས་ཏེ།` |
| 2107 | The heading was split into `### ༈ ཡན་ལག་རྒྱས་པར་བཤད་པ་ལ་དྲུག་ལས། །` and `### དང་པོ་སྦྱིན་པའི་ཕ་རོལ་ཏུ་ཕྱིན་པ་ལ།` |
| 3845 | A blank line and `### དེ་ལ་ས་དང་པོའི་མིང་གི་ཁྱད་པར་ནི།` were added after the long heading |

Net effect: +7 lines, 145 headings became 150. Checked afterwards: exactly two lines now end with a trailing space (lines 148 and 1812 of the current file). The new headings at current lines 1811/1812, 1814, 1822/1823 and 2111/2112 lack the blank line that every earlier heading had (before and/or after): 1811 and 1812 have none between them or after, 1812 and 1814 have none before, 1822 and 2111 have none after, 1823 and 2112 have none before. To revert, apply the reverse of the table to `jewel_benchmark_edit007.md` plus the Edit 008 insertion of `དུག་` (line 2195 there).

Also on 2026-12-11: `sabcad_status_report.md` was refined using Tenzin's comments. It now records the corrections above, the headings that probably need separating (closing particle with ། །), the chapters whose first line and the final བསྔོ་བ། section have no heading, and the line-break separation counts. The depth or level of each ས་བཅད། is deferred.

---

## Record (manual changes by Tenzin, second round): further corrections in `jewel_benchmark_edit008.md`

On 2026-12-11 (checked about 12:50 IST) Tenzin had corrected most of the headings listed in `sabcad_status_report.md`, again by hand in `jewel_benchmark_edit008.md` itself. These are aggregate figures from a re-check of the file; I did not keep the earlier copy, so there is no line-by-line difference table for this round.

| Measure | Before this round | Now |
|---|---|---|
| Size | 964,066 bytes | 964,270 bytes |
| Lines | 4,506 | 4,612 |
| `###` headings | 150 | 173 |
| Headings with a closing particle and `། །` followed by more text | 8 | 0 |
| Run-on headings (single shad, no closing particle) | 6 | 1 (line 1584) |
| Chapters whose first line is a heading | 5 of 21 | 6 of 21 (plain text still in chapters 1 to 8, 13, 15, 16, 18 to 21 and the colophon after the last `---`) |
| Lines ending in a trailing space | 2 (148, 1812) | 37 |
| Headings with no blank line before or after | 7 | 1 (line 710, no blank before) |

Not yet done by Tenzin, as of this check: headings for the chapter-opening lines named above, the བསྔོ་བ། part (lines 4605 to 4611 after the last `---`), and the stretches of text before the first heading in chapters 13 (154 lines), 16 (117) and 20 (88). The trailing spaces should be swept in a later edit.

---

## Edit 009: latest edition (snapshot of Tenzin's hand corrections, no change by Claude)

| Field | Value |
|---|---|
| Date / time | 2026-12-11, about 13:00 IST (UTC+05:30) |
| Requested by | Tenzin ("update in obsidian and prepare the latest edition") |
| Input | `jewel_benchmark_edit008.md` as saved by Tenzin at the time (964,271 bytes, 4,612 lines) |
| Output | `jewel_benchmark_edit009.md` (964,271 bytes, 4,612 lines) |
| Operation | Byte-for-byte copy. No character was added, deleted or changed by Claude |

### Purpose
`jewel_benchmark_edit008.md` had been corrected by hand in place (see the two manual-change records above), so it no longer matches the Edit 008 output. Edit 009 fixes that state as a separate file, so the latest edition has its own name and Tenzin can keep editing without changing it. Further work by Claude starts from `jewel_benchmark_edit009.md`.

### State of this edition
- 173 `###` headings; 0 headings with a closing particle and `། །` followed by more text; 1 run-on heading (line 1584); every heading has a blank line before and after.
- 37 lines end in a trailing space (lines 148, 425, 429, 513, 517, 543, 551, 555, 559, 569, 710, 1162, 1314, 1320, 1324, 1330, 1334, 1340, 1342, 1416, 1543, 1547, 1551, 1555, 1584, 1880, 1884, 1896, 1977, 1983, 1987, 1991, 2001, 2016, 3216, 3224, 3233), not yet swept.
- Still open: headings for the plain-text chapter openers (chapters 1 to 8, 13, 15, 16, 18 to 21), the བསྔོ་བ། part after the last `---`, and text before the first heading in chapters 13, 16 and 20.
- `sabcad_status_report.md` was refreshed for this edition.

### Checksum (SHA-256)
- `jewel_benchmark_edit009.md`: `49de5aa49adcd76f15bd505f863f91244cda00b3d3ac3714aff65a0de258a60a`

### Revert
Use `jewel_benchmark_edit007.md` plus the manual changes recorded above, or the earlier numbered files. `jewel_benchmark_edit008.md` on disk is Tenzin's working copy and may differ from edit009 if he keeps editing it.

---

---

## Edit 010: citation split (intro / citation / closer)

- **Date/time:** 2026-12-11 (IST), requested by Tenzin.
- **Input:** `jewel_benchmark_edit009.md` (964,380 bytes, as hand-edited by Tenzin up to mtime 1796983596406). **Output:** `jewel_benchmark_edit010.md` (964,552 bytes, SHA-256 `e5c7884935755f32d0af0ebd951634f20b0fe8e2424bcd4dc9dce9eb8417c27e`). The input file is unchanged.
- **Operation:** on 37 lines of edit009 (line numbers of edit009: 970, 974, 1028, 1036, 1118, 1133, 1211, 1317, 1414, 1484, 1498, 1502, 1554, 1633, 2368, 2372, 2426, 2431, 2470, 2483, 2581, 2638, 2642, 2800, 2894, 2898, 2977, 3046, 3292, 3393, 3424, 3532, 3567, 3702, 3706, 3948, 4082) a blank line (`\n\n`) was inserted at each split point, 70 insertions in total. No other character was added, removed or reordered, except trailing-space normalisation at the new line ends (below).
- **Rule:** an introduction ending in `…ལས།` / `…ལས་ཀྱང་།` / `…ཞལ་ནས་ཀྱང་།` is followed by a citation, so: (1) split directly after the introduction; (2) split directly before the closer `ཞེས་གསུངས་སོ། །` / `ཅེས་གསུངས་སོ། །` when the closer lies in the same line. Result: intro block / citation block / block starting with the closer (the text after the closer stays in the same block as an འགྲེལ་བཤད། segment, per Tenzin's ruling). Where the line has no closer (or the cited text continues in the next lines), only split (1) was made.
- **Sources of the split points:** 30 lines from the "clear" rows of `citation_split_proposals.md` (matched again by text against edit009, since line numbers had shifted); 7 further lines with the introduction `བྱང་ས་ལས།` (Tenzin's instruction: after `བྱང་ས་ལས།` a citation always follows): edit009 lines 2372, 2638, 2642, 2894, 2898, 3046, 3292 (lines 2372, 2638, 2894, 2898 got split (1) only).
- **Trailing space rule (Tenzin):** a block that ends in a single shad keeps one space after it. Applied to every block created by this edit (the intro blocks end with `། `). Blocks ending in `། །` get no space.
- **NOT changed / skipped:** edit009 line 508 (`…གདམས་ངག་ལ་རག་ལས།` is a verb, not an introduction, false match); line 4326 (`བྱང་ས་ལས།` inside a « » quotation line); 6 "clear" rows (originally ch. 2 l. 344, ch. 3 l. 385, 391, 406, ch. 13 l. 2658, ch. 14 l. 2847) which Tenzin had already split by hand; the 32 "check" cases and the unresolved cases (`unresolved_cases.md`). Existing lines elsewhere were not touched.
- **Verification:** removing all whitespace from edit009 and edit010 gives identical character streams (PASS); 37 lines changed; line count +70·2 = +140 blank/new lines.
- **Revert:** replace every `\n\n` that sits at one of the split points on the lines above by nothing (join the blocks), and strip the single trailing space of the intro blocks; or simply keep using `jewel_benchmark_edit009.md`.

---

## Manual changes by Tenzin in `jewel_benchmark_edit010.md` (after Edit 010)

- **Date:** 2026-12-11 (IST). Not made by Claude; recorded from a comparison of Claude's Edit 010 output (4,830 lines, SHA-256 `e5c7884935755f32d0af0ebd951634f20b0fe8e2424bcd4dc9dce9eb8417c27e`) with the file as Tenzin had it when staged at mtime 1796996671710 (964,645 bytes, 4,911 lines, SHA-256 `5e1620b8404956b4455cfa96f3c2903992de5fe688630808e5d6a6ac7b798a75`).
- **Figures:** 42 changed regions (26 with non-whitespace changes, 16 only line breaks/spaces); lines 4,830 → 4,911; lines starting with `«` 180 → 176; lines with a trailing space 137 → 165.
- **Patterns:** (1) citations split into introduction / citation / closer blocks (the splits Claude had made once were completed, e.g. by separate `ཞེས་པ་དང་། ` and `དེ་ལྟར་ཡང་། ` blocks); (2) verse inside a citation written one verse line per line, each ending `། །`, with the `« »` removed; (3) a next-citation introduction joined to the preceding closer line (e.g. around line 3963); (4) `། །` added before a closing `»` (lines 882, 3620, 3900); (5) content-level corrections at about lines 2494–2498, 3647 and 3770–3772; (6) trailing space after a block-final single shad.
- A line-by-line diff was not stored; the SHA-256 values above identify both states.

---

## Edit 011: metered verse in « » split into verse lines

- **Date/time:** 2026-12-11 (IST), requested by Tenzin.
- **Input:** `jewel_benchmark_edit010.md` as above (964,645 bytes, SHA-256 `5e1620b8404956b4455cfa96f3c2903992de5fe688630808e5d6a6ac7b798a75`). **Output:** `jewel_benchmark_edit011.md` (964,622 bytes, SHA-256 `e43b9f4aee0aaa7d21376f967a820660a65680c2d948fe82c95453eb19904235`). Input unchanged.
- **Operation:** on 9 lines of edit010 (line numbers 802, 828, 882, 2923, 3279, 3470, 3492, 3685, 3720) the quote marks `«` and `»` were removed and the line was split at every shad group (`། །`, or a single shad after ག/ཀ/ཤ) into one verse line per line (lines 4,911 → 4,922). The blocks stay separated from their neighbours by the existing blank lines.
- **Shad rule at each verse line end:** `། །`; a single shad after one space if the last syllable's base letter is ག, ཀ or ཤ (also with ི ུ ེ ོ). Applied to all new lines. All 9 lines already ended in a double or required single shad, so no shad was added or changed; line 802 lost a stray closing `»` (its opening `«` had already been removed by hand).
- **Line numbers → new lines:** 802 → 3 lines (7, 6, 7 syllables); 828 → 2; 882 → 2; 2923 → 2; 3279 → 2; 3470 → 3; 3492 → 2; 3685 → 2; 3720 → 2.
- **NOT changed:** line 3101 (verse line plus prose, left as it is per Tenzin); all other `« »` lines (prose citations); verse-like lines outside « ».
- **Verification:** removing all whitespace and the characters `«` `»` from edit010 and edit011 gives identical streams (PASS).
- **Possible missing double shad (reported, not changed):** edit011 lines 3396 (`བདག་དང་གཞན་དུ་མཉམ་པ་ནི།`) and 3554 (`ཇོ་བོའི་བྱང་ཆུབ་ལམ་སྒྲོན་དུ།`), first lines of verses that end in a single shad.
- **Revert:** use `jewel_benchmark_edit010.md` (not modified by this edit).

---

## Edit 012: trailing space after single shad before a « » quotation

- **Date/time:** 2026-12-11 (IST), requested by Tenzin (review comment "needs a space" on the group "before a « » quotation" of `single_shad_no_space.md`).
- **Input:** `jewel_benchmark_edit011.md` as Tenzin had it at mtime 1796998128175 (964,628 bytes, SHA-256 `e1f1ad7edf7e800fb15ce94d8dcb5dfa0e1ba34ed6f30c6d5771524da04b88f2`). Note: edit011 had been hand-edited after Claude's Edit 011 (same byte size as before, 964,628; line numbers 6 lower than in the report file). **Output:** `jewel_benchmark_edit012.md` (964,636 bytes, SHA-256 `e78b3a9b3997f8197febe5defeb8ea0217b93298a04961144729cedfd3b00cd0`). Input unchanged.
- **Operation:** one space (U+0020) appended at the end of 8 lines of edit011 (lines 1358, 1366, 1725, 3325, 3365, 3738, 4642, 4715): each ends in a single shad `།`, has no trailing space, and is followed (after a blank line) by a line starting with `«`. +8 bytes.
- **Rule:** a block that ends in a single shad keeps one space after it.
- **NOT changed:** the other 631 single-shad block ends of `single_shad_no_space.md` (introductions, verse/adjacent lines, other block ends), pending Tenzin's decision.
- **Verification:** exactly 8 lines differ; removing the added space from them restores edit011 byte-exactly (PASS).
- **Revert:** use `jewel_benchmark_edit011.md` (not modified).

---

## Edit 013: trailing space after single shad at introductions / bridges

- **Date/time:** 2026-12-11 (IST), requested by Tenzin (review comment "needs a space" on the group "introduction before a citation / bridge" of `single_shad_no_space.md`).
- **Input:** `jewel_benchmark_edit012.md` (964,636 bytes, SHA-256 `e78b3a9b3997f8197febe5defeb8ea0217b93298a04961144729cedfd3b00cd0`). **Output:** `jewel_benchmark_edit013.md` (965,153 bytes, SHA-256 `593ebe86d23d809564abe3b387322027dbe165eecbdc9376515ae7e3c91c68f9`). Input unchanged.
- **Operation:** one space (U+0020) appended at the end of 517 lines (+517 bytes). Selection criteria, all required: the line is not a heading (`#`), not `**…**`, not `---`; it ends in a single shad `།` (not `། །`) with no trailing space; a non-blank line follows somewhere below; and its last words match one of `ལས།`, `ལས་ཀྱང་།`, `ཇི་སྐད་དུ།`, `ཞེས་པ་དང་།`, `ཅེས་པ་དང་།`, `དེ་ལྟར་ཡང་།`, `ཞལ་ནས་ཀྱང་།` (regex `(ལས|ལས་ཀྱང་|ཇི་སྐད་དུ|ཞེས་པ་དང་|ཅེས་པ་དང་|དེ་ལྟར་ཡང་|ཞལ་ནས་ཀྱང་)།$`). Line numbers in edit012: first 25, 29, 33, 37, 44; last 4872, 4884, 4891 (full list reproducible with the regex).
- **Rule:** a block that ends in a single shad keeps one space after it.
- **NOT changed:** the other single-shad block ends of `single_shad_no_space.md` ("other block end", "verse / adjacent line"), pending Tenzin's decision. The 8 lines before « » quotations had their space in Edit 012.
- **Verification:** 517 lines differ and each differs only by one added trailing space (PASS; exact check by comparing line by line).
- **Revert:** use `jewel_benchmark_edit012.md` (not modified).

---

## Edit 014: trailing space after single shad, group "other block end"

- **Date/time:** 2026-12-11 (IST), requested by Tenzin (review comment on the group "other block end" of `single_shad_no_space.md`: all need a space, except those ending in `ག །` where it must first be checked whether it is a metered verse or a རྫོགས་ཚིག).
- **Input:** `jewel_benchmark_edit013.md` (965,153 bytes, SHA-256 `593ebe86d23d809564abe3b387322027dbe165eecbdc9376515ae7e3c91c68f9`). **Output:** `jewel_benchmark_edit014.md` (965,205 bytes, SHA-256 `a6f5b0dbe16ec959c93b36b5ecec3d14732d790fac8abbfff197bca6e369acfc`). Input unchanged.
- **Operation:** one space (U+0020) appended at the end of 52 lines (+52 bytes). Lines of edit013: 7, 63, 127, 141, 195, 372, 435, 495, 515, 602, 623, 741, 827, 854, 994, 1258, 1306, 1326, 1567, 1700, 2160, 2212, 2258, 2275, 2358, 2528, 2614, 2757, 2773, 2863, 3054, 3229, 3464, 3640, 3659, 3676, 3809, 3814, 3821, 3827, 3834, 3848, 3854, 3864, 4091, 4121, 4149, 4186, 4559, 4588, 4646, 4800. Selection: not heading/`**`/`---`; ends in a single shad `།` (not `། །`) with no trailing space; a non-blank block follows after a blank line (not directly adjacent); not an introduction by the regex of Edit 013; next block does not start with `«`; and the last syllable does NOT end in ག/ཀ/ཤ (also with ི ུ ེ ོ).
- **NOT changed:** 18 lines ending in a ག/ཀ/ཤ-type syllable + ` །` (edit013 lines 304, 554, 803, 813, 917, 1023, 1499, 1893, 2217, 2738, 2794, 3570, 3812, 3819, 3867, 4168, 4882, 4900), left for Tenzin's decision (list in the side panel `g_endings_to_check.md`: metered verse or རྫོགས་ཚིག). The 41 adjacent verse lines `… ག །` need no space (Tenzin's rule), and are unchanged.
- **Verification:** 52 lines differ, each only by one added trailing space (PASS).
- **Revert:** use `jewel_benchmark_edit013.md` (not modified).

