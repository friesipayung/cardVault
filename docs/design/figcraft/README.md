# CardVault — Liquid Glass exploration (Xiaomi 15)

Updated, research-led FigCraft redesign for the existing Wails v3 + SvelteKit loyalty-card app. The earlier prototype is preserved as source history. Platform research: `../research/liquid-glass-platform-research.md` (official Apple HIG, Android Developers and Xiaomi Global; accessed 2026-12-05). Liquid Glass is used as a sparse functional layer for floating navigation, not as a material across all content; forms, data panels, barcode previews and status copy stay on stable surfaces. This is a visual Android translation, not native iOS Liquid Glass or an assertion that Wails/HyperOS exposes Apple's system material/API.

**Design:** midnight ink, layered surfaces, teal/mint actions, restrained card artwork, translucent navigation. Shared bottom navigation: Kartu, Pindai, Lainnya. Settings-like provider, backup and NFC screens live under Lainnya. Fourteen 393 × 852 logical-unit frames cover Wallet, Kartu, Tambah kartu, NFC & lainnya, Pindai barcode, Provider, Cadangan & pulihkan, Dompet kosong, Edit kartu, Tambah provider, Konfirmasi pemulihan, Siap memindai QR, Kode QR ditemukan and Konfirmasi hapus.

**Product truth:** repo has card/provider CRUD, barcode/QR rendering, `html5-qrcode` camera scan (environment camera; QR default), JSON export/import, NFC UID capture and `NFCService.Simulate` returning a stored UID. No operational Android HCE/APDU service was found. UI calls emulation unavailable and does not depict the simulation method as live emulation. Card art/counts/provider list/backup counts are sample content, not live data. Barcode sample is marked non-scannable. Import adds records and does not deduplicate. Privacy wording avoids unverified claims that data never leaves the device. QR result, destructive confirmation and other interaction states are mock flow states pending implementation.

## Files

- `cardvault-prism-folio.figcraft` — editable native FigCraft source.
- `prism-folio.json` — reproducible build script.
- `prism-pages/` — one 2× PNG per screen (786 × 1704 px).
- `prism-overview.png` — final 14-screen contact sheet.
- `prism-audit.json` — repeatable accessibility audit.
- `prism-folio-build.log` — generated FigCraft command results.
- `../research/liquid-glass-platform-research.md` — cited platform research.

## Verification

- FigCraft 0.19.0 generated the document; `cli info`: 14 top-level mobile frames, 358 nodes, no missing fonts or import notes.
- Individual PNGs exported at 2× and visually reviewed. Overview rebuilt from all final screen renders.
- Accessibility audit preset `accessibility`: score 100, zero findings, not truncated, no unchecked rules. This is not a measured WCAG contrast assessment over all glass backdrops, nor Android TalkBack testing.
- Prototype flow can be previewed from Wallet. Frame dimensions/system chrome approximate the target; they are not verified Xiaomi 15/HyperOS insets.

## Before coding

1. Map screens to Svelte routes/components; wire CRUD, provider, scanner and JSON service bindings; implement loading, empty, error and success states.
2. Implement delete confirmation, mask/unmask, validation, save feedback and backup-preview parsing; remove hard-coded sample data.
3. Confirm QR formats and camera permission/error flow in `html5-qrcode` and Android Wails host.
4. Keep HCE disabled until a native Android HCE/APDU service is implemented and tested for authorised, compatible profiles.
5. Verify edge-to-edge insets, gestural/3-button navigation, keyboard, dynamic type, TalkBack, high contrast, opaque/reduced-transparency fallback and glass compositing on the actual Xiaomi 15. No application code was changed in this design task.

---

## Archive: previous Prism Folio draft

The original warm-paper four-frame exploration files remain in this folder (`cardvault-xiaomi15.figcraft`, `xiaomi15-wallet.json`, `cardvault-xiaomi15.png`) for comparison; they are superseded by the newer Liquid Glass design above.

### Previous direction notes

- Four portrait frames (393 × 873): Wallet/folio, Add card, Card details/compatibility, Ready to tap; warm paper, forest green, terracotta and serif headings.
- Earlier audit and device-testing observations apply to the archived export only; use the newer audit and files listed above for current handoff.

### Legacy safety note

The NFC and privacy limitation still applies: NFC read, provisioning, HCE emulation, Android default-service selection, secure storage and runtime NFC status are not verified by these design artifacts. Example cards are fictitious and must not be presented as tested card profiles. Future emulation must be limited to technically supported cards the user is authorised to use; protected access/transit cards may not be compatible.

### Legacy verification

- FigCraft 0.19.0 CLI created the previous export. Its original audit score was 100, but it predates this redesign and is not the current audit.
- No Xiaomi 15 on-device verification is implied by either mockup.

### Legacy next steps

Refer to the current “Before coding” checklist above for work required before implementation.


