# Steering wheel handsfree buttons for the 9-3 MY2007+ BCM

T2App programming package (Settings > Programming package): the 9-3 MY2007+ BCM software 12843164AA patched so
that the steering wheel answer / hang up buttons reach the infotainment bus. The stock BCM forwards only volume
and back/forward, so btchanger in XM mode could not answer or end calls from the wheel.

| Package | BCM software | BCM hardware | Replaces | Tested |
|---|---|---|---|---|
| bcm_wheel_12843164_4.zip | 12843164 (patched) | 12769682 | 12778376, 12843164 | car 2026-11-29 |

- Programming: SPS > BCM > Request Info, then Program ECU. A BCM on 12778376 is updated to 12843164 at the same time
  (what TIS2Web offers for it anyway).
- Buttons: volume and back/forward are stock; answer and hang up are added; left pad up / down / set stay unused.
- btchanger: head unit type "NG 9-3 2007- patched BCM" or "NG 9-3 NAVI 2007- patched BCM" (btchanger after
  3.3.2, source commit ce00143). During a call answer / hang up work and back/forward are ignored.
- Details, tools and reverse engineering notes: btchanger source `bcm_patch/`.
