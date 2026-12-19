# MedCycle

**AI-Powered Pharmaceutical Packaging Waste Management System**
Supports **SDG 12.8**: improve awareness of sustainable lifestyles.

MedCycle helps people sort and track *empty medicine packaging* (blister strips, bottles, vials, cartons, tubes, inhalers) so it ends up in the right waste stream.

> **Safety:** MedCycle handles packaging only. It never collects or redistributes medicines. Leftover or expired medicine must go to a local pharmacy, hospital or authorised take-back scheme. All disposal suggestions are AI-assisted and must be verified against local rules.

## Features (prototype)
| Module | What it does |
|---|---|
| AI packaging scanner | Upload a photo or pick a sample pack; the app suggests the package type with a confidence score (placeholder logic) |
| Smart disposal recommendations | Part-by-part advice: recycle, general waste, special handling, take-back only |
| Digital waste passport | Unique ID and a Logged → Sorted → Delivered trail per pack |
| Collection centre locator | Filter sample centres by what you are dropping off |
| Environmental impact dashboard | Packs delivered, material diverted, estimated CO2e avoided |

## Run it
No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

To host on GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.

## Prototype limitations
- Recognition is simulated; a real vision model is not connected.
- Centres, package weights, CO2 factors and disposal rules are invented sample data.
- The passport code is a decorative pattern, not a scannable QR code.
- Passports are stored in the browser (`localStorage`) only; there is no backend.

## Roadmap
1. Replace the placeholder with an image classification model trained on pharmaceutical packaging.
2. Connect a verified register of take-back points maintained by local authorities.
3. Generate real QR passports and a backend to store them.
4. Region-specific disposal rules with a source link for each recommendation.
5. Replace estimated weights and CO2 factors with measured or published values.

See `docs/` for the project brief and safety policy.

## License
MIT, see `LICENSE`.
