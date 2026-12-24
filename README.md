# Monitoring Dashboard

Map and analysis of flex, wall painting and OOH sites across Punjab, as of 23 December 2026.

- **AC map, PC map and Highway map**, with filters for type, PC, AC, highway and vendor
- **Analysis** tab with counts by highway, PC, AC, date and agency

## Run it

The page loads its data files, so open it through a web server, not by double-clicking:

```
python3 -m http.server 8000
```

Then open http://localhost:8000. It also works on GitHub Pages with no build step.

## Files

| File | Contents |
|---|---|
| `index.html` | The whole app: layout, styles and code |
| `sites.json` | One row per site |
| `geo.json` | AC and PC boundaries, highways and towns |
| `roads.json` | Local roads shown when zoomed in |

OOH and caretaker photos open for everyone. Other flex and wall painting photos need the private team link, because the vendor portal keys are not stored in this repository. Opening the team link once is enough: that browser remembers it.

## Sources

AC and PC boundaries: DataMeet. National highways: datta07/INDIAN-SHAPEFILES. State highways and local roads: NIC Bharatmaps, via ramSeraph/indian_transport. Town names: GeoNames.
