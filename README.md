# KML / KMZ Coordinates to Excel

A Claude skill that reads a Google Earth **KML** or **KMZ** file and gives you the placemark coordinates in degrees, minutes and seconds (DMS), either as a table in the chat or as an Excel file.

Example of the DMS format:

```
1°34'40.73"N 103°38'3.41"E
```

## What it does

- Opens a `.kml` file, or a `.kmz` file (a KMZ is just a zipped KML).
- Finds the placemarks you ask for, for example `GZ01` to `GZ04`.
- Converts each point to DMS, latitude first, then longitude.
- Shows the result as a table in the chat.
- If you ask, builds an Excel file (`.xlsx`) with one row per zone and one column per point.

## Excel layout

| Zone | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Activity (Green Zone) | GZ01 | GZ02 | GZ03 | GZ04 |
| Geo-fencing (Yellow Zone) | YZ01 | YZ02 | YZ03 | YZ04 |
| Risk (Red Zone) | RZ01 | RZ02 | RZ03 | RZ04 |
| Boundary (Blue Zone) | BZ01 | BZ02 | BZ03 | BZ04 |

Each cell shows the latitude on one line and the longitude on the next. If your table looks different, tell Claude and it will copy your layout.

## How to use it

1. Add `SKILL.md` to Claude as a skill.
2. Upload your KML or KMZ file in a chat.
3. Type `/kml-coordinates-to-excel`, or just say something like: *"Convert the GZ, YZ, RZ and BZ coordinates in this file to an Excel table."*

## Good to know

- The coordinates in Excel are stored as **text**, so the °, ' and " symbols stay. You can't use them in Excel calculations.
- Altitude and Google Earth camera settings are left out.
- If a placemark name you ask for is not in the file, Claude tells you which one is missing instead of guessing.
- Only the first KML inside a KMZ is used. If there is more than one, Claude tells you which one.

## Files

- `SKILL.md`: the skill itself.
- `README.md`: this page.

## Licence

Free to use and share. Add a licence of your choice (for example MIT) if you want to set clear terms.
