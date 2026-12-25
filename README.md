# Monitoring Dashboard

Map and analysis of flex, wall painting, OOH and DWP (digital wall painting) sites across Punjab, as of 23 December 2026. The map stays blank until a type is chosen.

- **AC map, PC map, District map and Highway map**, with filters for type, PC, AC, district, highway and vendor
- **Analysis** tab with one tab per creative (DWP, Flex, OOH, Wall painting): allocated and done for focus and non-focus ACs and vendors, then district, PC and highway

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
| `sites.json` | One row per flex, wall painting and OOH site |
| `geo.json` | AC and PC boundaries, highways and towns |
| `dwp.json` | Visited DWP (digital wall painting) sites with their photo links. Loaded only when DWP is chosen |
| `progress.json` | Allocation and work done by AC and vendor for each creative |
| `led.json` | LED vans, one per AC, with vendor, vehicle, driver and operator names and numbers |
| `roads.json` | Local roads shown when zoomed in |

Every site with a photo links to it. Caretaker wall painting photos are in Google Drive.

## Sources

AC and PC boundaries: DataMeet. National highways: datta07/INDIAN-SHAPEFILES. State highways and local roads: NIC Bharatmaps, via ramSeraph/indian_transport. Town names: GeoNames.
