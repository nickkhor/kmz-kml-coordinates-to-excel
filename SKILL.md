---
name: "kml-coordinates-to-excel"
description: "Use when the user uploads a Google Earth KML or KMZ file and wants placemark coordinates in degrees/minutes/seconds (e.g. 1°34'40.73\"N 103°38'3.41\"E), or as an Excel table of zones (GZ/YZ/RZ/BZ)."
---

# KML / KMZ coordinates to DMS, and to an Excel zone table

The user is not a programmer. Use plain words, do the work, and give a short result (what now works, where the file is). Do not explain the code.

## Steps

1. **Read the file** the user uploaded. It can be a `.kml` or a `.kmz` (a KMZ is a zipped KML).
   - `.kml`: parse it directly.
   - `.kmz`: open it as a zip and read the KML inside without extracting anything to disk, e.g. `z = zipfile.ZipFile(path); names = [n for n in z.namelist() if n.lower().endswith('.kml')]; root = ET.fromstring(z.read('doc.kml' if 'doc.kml' in names else names[0]))`. Ignore pictures and icons in the zip. If there is more than one KML inside, say in one line which one you used. If there is none, tell the user the KMZ has no coordinates file.
   - Decide by the file's contents, not only its name: a file starting with `PK` is a zip.
   - Placemarks sit inside `<Folder>` elements (e.g. GZ, YZ, RZ, BZ). Point placemarks have `<Point><coordinates>`; zone shapes have `<Polygon>` with several coordinates.
2. **Remember the KML order is longitude,latitude,altitude.** Output is always latitude first, then longitude.
3. **Convert to degrees-minutes-seconds** with a script (do not do it by hand):
   - Format: `1°34'40.73"N 103°38'3.41"E` (seconds to 2 decimals, no leading zeros, N/S and E/W from the sign).
   - Use Decimal rounding (round half up) and carry over if seconds reach 60 or minutes reach 60.
   - Parse with `xml.etree.ElementTree`, namespace `http://www.opengis.net/kml/2.2`. Run Python with `-I`.
   - Sanity check: lat 1.57797928902042 → `1°34'40.73"N`; lon 103.6342796427508 → `103°38'3.41"E`.
4. **Answer in chat first** with a table:
   - The placemarks the user named (default: GZ01-04, YZ01-04, RZ01-04, BZ01-04).
   - If they say "all placemarks", also include other points (e.g. Take-Off/RTH, the site point) and the zone polygon corners. A polygon's last corner repeats the first, so list it once.
   - Skip altitude and camera (LookAt) data; say so in one line.
5. **If they want Excel**, build an .xlsx with openpyxl (Arial font, centred, thin borders, wrapped text):
   - Header row: `Zone | 1 | 2 | 3 | 4`.
   - Rows: `Activity (Green Zone)` = GZ01-04, `Geo-fencing (Yellow Zone)` = YZ01-04, `Risk (Red Zone)` = RZ01-04, `Boundary (Blue Zone)` = BZ01-04. Row labels have a line break before the bracket.
   - Each cell holds latitude, a line break, then longitude, stored as text so Excel keeps the ° ' " symbols. Set row height ~34, column A width 18, other columns 22.
   - Name the file with letters, digits, spaces and `. _ -` only (e.g. `Tiara_Zone_Coordinates.xlsx`). Check the saved cells against the DMS values, then send the file.
6. **Finish** with 2-3 lines: what was made, that coordinates are text (not usable in Excel calculations), and what was left out.

## Rules

- Use British English. Confirm before overwriting any file the user already has.
- If a requested placemark name is not in the file, say which one instead of guessing.
- A KMZ works exactly like a KML once opened: same DMS format, same Excel layout. The user does not need to convert it first.
- If the user's table layout differs from the one above, copy their layout exactly.