# CardVault — UI/UX exploration (Xiaomi 15)

Exploratory FigCraft prototype for the existing Wails v3 + SvelteKit mobile app. Native FigCraft source is `cardvault-xiaomi15.figcraft`; reproducible command script is `xiaomi15-wallet.json`; overview PNG is `cardvault-xiaomi15.png`.

## Scope

Four portrait frames (393 × 873 design units): Wallet/folio, Add card, Card details/compatibility, Ready to tap. Prototype links connect the primary actions and return path. Direction: editorial card folio, warm paper, forest green and restrained rust, with serif display headlines. Designed around the Xiaomi 15 Android target, but not verified against Xiaomi hardware or exact HyperOS system insets.

## Safety and product truth

This is UI/UX only; NFC read, provisioning, HCE emulation, Android default-service selection, secure storage and runtime NFC status are not implemented here. Example Kopi Sore/Ruang Buku cards and compatibility status are fictitious. Do not present example data as a tested card profile. Limit future emulation to technically supported card profiles the user is authorised to use. Many access/transit credential systems are cryptographically protected, issuer-controlled or otherwise incompatible with generic Android HCE; do not imply they can be copied.

## Verification

- Generated with FigCraft 0.19.0 CLI.
- `cli info` reported 80 nodes, 4 frames, no missing fonts, no import notes.
- `cli render` produced `cardvault-xiaomi15.png` (1683 × 873, four frames laid side-by-side).
- FigCraft Accessibility audit: score 100, no reported findings in this audit. This is not an on-device accessibility test; Android safe areas, large fonts, touch-target, TalkBack, HyperOS and HCE behaviour still require device testing.
- Visual review noted small support copy; text was increased to at least 11 px in the design and contrast colors were adjusted. Sort and NFC headers were shortened to fit.

## Next steps before implementation

1. Validate native Android HCE/APDU and NFC card-read requirements for the permitted loyalty card types, then update UI states to match actual device capability.
2. Add Xiaomi 15 status/navigation bars and safe insets; test at display/font scaling and light/dark system settings.
3. Review the flow on device with TalkBack and minimum touch targets.
4. Map frames into the SvelteKit/Wails implementation only after product copy and HCE feasibility are confirmed.
