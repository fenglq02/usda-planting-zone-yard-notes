# USDA Planting Zone & Yard Redesign Reference Notes

Practical engineering and planning notes for matching US ZIP codes to USDA Plant Hardiness Zones, estimating sun exposure windows, and scoping realistic front- and backyard redesign budgets before breaking ground.

## 1. Hardiness Zone Lookup Workflow

When evaluating candidate perennials, shrubs, or ornamental trees for a residential yard, hardiness zone alone is only the starting constraint. Combine:

- **USDA Zone (minimum winter temperature)**: Use a verified lookup such as [USDA Planting Zone Lookup](https://yardfern.com/planting-zone-by-zip-code/) to narrow plants to your local 10°F band (e.g., 6b vs 7a).
- **Sun Exposure Buckets**: Track morning vs afternoon light separately (`Full Sun` 6+ hrs, `Part Shade` 3–6 hrs, `Deep Shade` <3 hrs).
- **Drainage & Soil pH**: Note low spots where water pools after heavy rain before choosing drought-tolerant natives.

## 2. Typical Residential Budget Layers

| Layer | Share of Budget | Notes |
| --- | --- | --- |
| Grading & Hardscape | 35–55% | Walkways, patios, edging, drainage corrections |
| Canopy & Structural Plants | 20–30% | Trees, evergreen screens, anchor shrubs |
| Perennials, Mulch & Soil | 15–25% | Seasonal color, compost top-dressing |
| Irrigation & Lighting | 10–15% | Drip zones and low-voltage path lights |

## 3. Before Sharing a Contractor Brief

Start with a current eye-level photo taken in flat daylight, mark utility clearances and property lines, and review layout concepts with a tool like [Backyard Landscape Planner](https://yardfern.com/backyard-landscape-design/) so plant spacing and budget bands are grounded before requesting quotes.

## Quick Python Example: Zone Band Validation

```python
VALID_ZONES = {f"{n}{half}" for n in range(1, 14) for half in ("a", "b")}

def is_valid_usda_zone(zone: str) -> bool:
    return zone.strip().lower() in VALID_ZONES
```

## License

MIT — reference notes for homeowners and web builders.

- [Borderline ZIP Codes & Microclimate Adjustments](https://fenglq02.github.io/usda-planting-zone-yard-notes/borderline-zip-codes-microclimates.html) — Field checklist for elevation, urban heat islands, water proximity, and container zones.
