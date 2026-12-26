# Clack Clack · Fox

A typing cat living on your Windows desktop. This is the **download page**; the source code is not public.

## Download

Grab the latest build from [Releases](https://github.com/Foxzhang9527/Clack-Clack-Fox/releases):

| File | What it is |
| --- | --- |
| `Clack-Clack-*-Windows-x64-Setup.exe` | Installer. Installs into the current user profile, no admin rights needed |
| `Clack-Clack-*-Share-Windows-x64.zip` | Installer + instructions + certificate in one zip, ready to forward to a colleague |
| `Clack-Clack-*-Portable-Windows-x64.zip` | Portable. Unzip and run, nothing written to the registry |
| `Fox-CodeSigning-Certificate.cer` | Optional. Import it and Windows stops warning about an unknown publisher |

## "Unknown publisher" on first run

The app is signed with a self-signed code-signing certificate (publisher Fox), which Windows
does not trust by default. Two ways to handle it:

1. Click "More info" → "Run anyway" — once is enough.
2. To never see it again: double-click `Fox-CodeSigning-Certificate.cer` → Install Certificate
   → Local Machine → Trusted Root Certification Authorities → finish.

## Usage

- The cat sits on your desktop; type on the keyboard and it reaches over to the matching key
- Right-click the cat: switch to another cat, "Have a smoke" close-up, Party Time DJ mode,
  stage size, settings, show/hide, click-through, pause, restart, quit
- Scheduled hand-over: pick the times (e.g. `09:00, 18:00`, 24h) and the cat swaps itself,
  with the hand-over stand-off animation; random or round-robin
- Party Time: play something with a beat and the keyboard is slapped away for a DJ desk; the
  lights and the cat's motion speed up and slow down with the song
- Input mirror HUD (off by default): top-left panel shows the keys you press, click type, wheel
  direction and pointer speed, fading out on its own
- Windows 10 / 11 x64 only. No account, no network, fully offline

## Notes

If antivirus flags it (global keyboard hooks are often caught by heuristics), add an exclusion.

The source is private and maintained by the author only.

## Changelog

### 0.2.60
- Hand-over stand-off reworked: the oncoming cat slowly crawls onto the desk, both crouch and
  hiss at each other, one jumps up onto the keyboard's top edge to show off, then both retreat.
- Always-on cigarette: a lit cigarette stays in the cat's mouth, the ember pulses and the smoke
  keeps drifting up; switchable in settings, and hidden during Party Time, hand-over and the
  smoke close-up.
- Input mirror HUD now defaults to off, so the desktop stays clean.
- Cat ears kept to the original pointed design after an ear experiment was rejected.

### 0.2.50
- Scheduled hand-over: set one or more daily times, the cat swaps itself with the original
  face-off animation; slots missed while the PC was off are skipped; random or round-robin.
- "Have a smoke" close-up: right-click the cat, the camera pushes in, it lights up, inhales,
  blows rings and flicks ash for ~10 seconds; any key or mouse movement ends it.
- Input mirror HUD: keycaps, left/right/double click, wheel direction and pointer speed in a
  small panel that fades out after 2.6 seconds; privacy mode shows dots only.
- 3D shading: warm key light, bottom falloff, rim light and a two-layer contact shadow,
  switchable in settings.

### 0.2.45
- Party Time follows the tempo: BPM is estimated from the music, slow songs slow the whole
  scene down, fast ones speed it up.
