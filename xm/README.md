# XM for the EU 9-3 NAVI head unit (EHU)

T2App programming packages (Settings > Programming package): the EU NAVI EHU software with XM support for the
btchanger in XM mode (head unit type GM NAV). XM is the CD tab without a disc, shown like an audio CD (title,
artist, channel; play time with btchanger 3.3.1 or later). A disc inserted plays as usual; AM, FM and AUX are stock.

| Package | EHU software | EHU hardware | Tested |
|---|---|---|---|
| navi_xm_12779111_c2350c3.zip | 12779111 | 12775955 | car 2026-11-29 |
| navi_xm_12781855_c2350c3.zip | 12781855 | 12780398, 12841613 | built only (ported from 12779111) |

Controls on the XM screen: SEEK = track, << / >> = rewind / fast forward (held), pause, RPT = btchanger pairing,
Random held 3 s = btchanger WiFi setup mode.

Changes in c2350c3 (since f949f05): the CD tab takes over from AM as well as from FM; the text session is asked for
again while the head unit keeps it closed; Sound setup buttons stay with the head unit; AUDIO from Sound setup
returns to the CD view (XM), not to AM / FM.
