# Domain Model

The core of the project is an **information model**: category tree > craft type > attribute definitions. When a user adds an entry, they only fill in the fields that the chosen craft type defines. They cannot add their own fields. This way every entry can be compared, filtered and searched by the computer.

![Domain model diagram](https://raw.githubusercontent.com/bparlaker/cmpe-git-practice/main/docs/domain-model.svg)

## 1. Category levels (3 levels)

1. **Level 1: Domain** (e.g. Textile Arts, Ceramics and Tiles, Paper Arts, Wood and Metal Crafts, Painting and Calligraphy)
2. **Level 2: Family** (e.g. Textile Arts > Flat-woven Rugs, Pile Rugs, Embroidery)
3. **Level 3: Craft Type** (e.g. Flat-woven Rugs > Kilim, Cicim, Zili, Sumak)

A craft entry is always attached to a level 3 craft type.

## 2. Entities

1. **Category**: name, level (1 or 2), parent category
2. **CraftType**: name, category (level 2), description, is predefined (yes or no), created by, status (approved or pending)
3. **AttributeDefinition**: belongs to a craft type; name, data type, unit, required (yes or no), allowed values
4. **CraftEntry**: title, craft type, owner, location (latitude, longitude, place name), images, personal story (the only free text), created at
5. **AttributeValue**: one value for one attribute definition of one entry
6. **Color**: name and color code from a fixed palette; an entry can have many
7. **Pattern**: name, craft type it belongs to, short meaning; an entry can have many
8. **Tag**: name, is predefined (yes or no); an entry can have many
9. **Report**: entry, reporter, reason, status (open or resolved)

## 3. Data types and units

1. **Measurement**: a number with a unit. Length in mm, cm or m; weight in g or kg; area in m². The system stores the base unit (cm, g) and converts for display.
2. **Single choice**: one value from a list (e.g. dye type)
3. **Multiple choice**: many values from a list (e.g. colors, patterns, materials)
4. **Year or period**: a year, a year range or a named period (e.g. Ottoman, 19th century)
5. **Location**: a map pin with latitude and longitude
6. **Yes or no**

There is no free text field except the personal story.

## 4. Example: the Kilim craft type

In class we were asked to research one local art and describe it in a machine-processable way. I chose **Kilim**, because its techniques, materials, dyes and motifs can be written as clear lists.

**Craft type:** Kilim (Textile Arts > Flat-woven Rugs > Kilim). Predefined.

### 4.1 Attribute definitions

1. **Width**: measurement, unit cm, required
2. **Length**: measurement, unit cm, required
3. **Weight**: measurement, unit kg, optional
4. **Weaving technique**: multiple choice, required. Values: slit tapestry, dovetailing, double interlocking, cicim, zili, sumak
5. **Warp material**: single choice, required. Values: wool, goat hair, cotton
6. **Weft material**: multiple choice, required. Values: wool, goat hair, cotton, silk
7. **Dye type**: single choice, required. Values: natural, synthetic, mixed, unknown
8. **Natural dye sources**: multiple choice, optional. Values: madder root (red), indigo (blue), walnut husk (brown), vine leaf (yellow), chamomile (yellow)
9. **Colors**: multiple choice from the color palette, required (at least 1)
10. **Patterns (motifs)**: multiple choice, optional. Values: elibelinde, koçboynuzu (ram's horn), bereket, göz (eye), muska (amulet), bukağı (hobble), sandık (dowry chest), kurt ağzı (wolf's mouth), su yolu (waterway), hayat ağacı (tree of life)
11. **Use**: single choice, optional. Values: floor rug, prayer rug, wall hanging, cushion, bag, cover
12. **Production place**: location (map pin), required
13. **Culture or community**: single choice, optional (e.g. Yoruk, Turkmen, Kurdish, village workshop)
14. **Production period**: year or period, optional
15. **Maker**: short name field, optional ("unknown" allowed)
16. **Condition**: single choice, optional. Values: new, good, worn, restored

### 4.2 Example entry (how the data looks)

- **Title:** Grandmother's kilim from Kayseri
- **Width** 120 cm, **Length** 180 cm
- **Technique:** slit tapestry
- **Warp:** wool; **Weft:** wool
- **Dye type:** natural; **Dye sources:** madder root, indigo
- **Colors:** red, dark blue, cream
- **Patterns:** elibelinde, su yolu
- **Use:** floor rug
- **Production place:** pin near Kayseri
- **Production period:** 1960s
- **Personal story (free text):** "My grandmother wove this for her dowry..."

Because the data is structured, the system can answer questions like *"show kilims dyed with madder root, with the elibelinde motif, longer than 150 cm"*.

### 4.3 Sources

- Kilim weaving techniques: https://www.kilim.com
- Kilim motifs and meanings: https://www.halicizade.com

## 5. Changes at the MVP (what the code does now)

This page is the plan from Milestone 1. While building the MVP I changed a few things. The model as it is in the code now, with a class diagram, is in [docs/design.md](https://github.com/bparlaker/cmpe-git-practice/blob/main/docs/design.md).

1. **Pattern is not its own entity.** The patterns of a craft type are the allowed values of its "Patterns" attribute (multiple choice). This is simpler and works the same way as the other choices. The short meaning of a pattern is not stored yet.
2. **CraftType has no approval status.** A new craft type can be used right away. Wrong or duplicate types are handled by the similar name warning and by reports to the admin.
3. **Data types:** "Location" is removed, because every entry already has a map pin. "Short text" (max 100 characters) is new, for names like the maker. Area (m²) is not used by any craft type yet, so it is not in the unit list.
4. **Images are optional.** An entry without a photo shows "no photo yet".
5. **New entities:** **Comment** (entry, author, text, created at) and **CraftEntry.is_hidden** for the admin's decision after a report.

## Related pages

- [[Requirements]] (FR-2.x and FR-3.x)
- [[Use Cases]]
- [[Mockups]]
