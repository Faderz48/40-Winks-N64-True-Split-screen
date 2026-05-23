<img width="1272" height="1197" alt="40 winks split screen" src="https://github.com/user-attachments/assets/3232c0f7-2af6-4dd5-a45a-7f0a3b4a9a7b" />




# 40 Winks N64 Top/Bottom Split-Screen Patch

This is an IPS patch for the Nintendo 64 prototype/homebrew release of
**40 Winks**. It changes the two-player split-screen layout from side-by-side
windows to larger top/bottom windows.

No ROM is included. You must provide your own legally obtained copy of the
original ROM.

## Files

- `patches/40winks-n64-top-bottom-fuller.ips` - IPS patch for the top/bottom
  split-screen layout.

## Required ROM

Use the clean original ROM:

```text
40 Winks (USA) (Aftermarket) (Unl).z64
SHA1: 420F0ED3B67F802B5F3AB4BD17167C266F8F36CE
MD5:  B88C172ED14F4ACB43C4A352D71CC640
```

## How To Patch

Use an IPS patcher such as Floating IPS:

1. Open Floating IPS.
2. Choose **Apply Patch**.
3. Select `patches/40winks-n64-top-bottom-fuller.ips`.
4. Select your clean original `40 Winks (USA) (Aftermarket) (Unl).z64` ROM.
5. Save the patched ROM under a new name.
6. Load the new patched ROM in your N64 emulator.

Keep your original ROM unchanged.

## Patch Details

The patch edits the live multiplayer viewport table:

```text
Player 1 pane: center_x=0.5, center_y=0.25, width=1.0, height=0.5
Player 2 pane: center_x=0.5, center_y=0.75, width=1.0, height=0.5
```

The patched ROM produced during testing had:

```text
SHA1: E23339EA3FA082A43FA6A7A3963FE6CF7127B3B7
Header CRC1/CRC2: 5C656460 2B5B4132
```

## Legal

This repository contains only patch data and documentation. It does not contain
the original game ROM or any copyrighted game assets.
