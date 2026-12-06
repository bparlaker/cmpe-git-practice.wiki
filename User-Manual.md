# User Manual

How to use the Local Art Archive: https://local-art-archive.onrender.com

The free server sleeps when nobody uses it, so the first page can take about a minute.

## 1. What the site is

An archive of local and traditional crafts (kilim, ebru, tiles, pottery, weaving and more). An entry is not free text. You choose a **craft type** and fill in the fields of that type: sizes with units, materials, techniques, patterns, colors and a pin on the map. The only free text is the **story** of the object.

You can look at everything without an account. To add something you need an account.

Most entries on the live site are demo data from 36 countries. Their stories, users and comments are made up for the demo, and the photos come from Wikimedia Commons with the author and licence under each photo. See [docs/demo-data.md](https://github.com/bparlaker/cmpe-git-practice/blob/main/docs/demo-data.md).

## 2. Looking around (no account needed)

- **Home:** the newest entries, the craft types and a search box.
- **Browse:** the tree Domain > Family > Craft Type, with the number of entries. Types without a family are under "Other crafts".
- **Search:** a keyword, a craft type, a color and a place. The keyword looks in the title, the place, the story, the stories of other people, the craft type, the field values, the tags, the colors and the parts (name, patterns, materials, techniques, tools). Every word you type has to be found somewhere in the entry, so "silver Bidar ewer" finds only entries that have all three words.
- **Filters of a craft type:** when you choose a craft type, the page shows the filters of that type, for example the length of a kilim, the motifs of a tile or the years of a period field (from year, to year). Sizes work in any unit (1.5 m is the same as 150 cm, 2 ft is about 61 cm) and with a comma (1,5).
- **Filters for parts:** you can also search by the material, the technique or the tool of a part, for example every entry that has a part made with a lathe.
- **Map:** every pin is the place where a craft was made. Type a place in "Go to a place", then press "List the entries in this area" to see only the entries on the visible part of the map. The button at the top right of the map switches between two map styles.
- **Stories:** all stories on one page, newest first.

## 3. The page of an entry

- **Photos:** click the big photo to open it and zoom in and out. Under the photo you see what it shows, when it was taken and who made the photo.
- **Attributes:** the fields of the craft type. A click on a value (for example a pattern or a color) shows the other entries with the same value.
- **Parts:** if the object has parts (a set, a costume), each part is listed with its size, materials, techniques, tools and colors.
- **Compare:** on the entry page, choose another entry of the same craft type in "Compare this entry with" and press the button. The two entries are shown side by side, field by field, and the page marks which values are the same and which are different.
- **The story** of the owner, and under it the **stories of other people** about the same object.
- **Production place** on a small map, with links "More from this place" and "On the big map".
- **Copy link** copies the address of the entry. **Data as JSON** gives the entry as data.

## 4. Sign up and log in

Click **Sign up**, choose a username, give an e-mail address and a password. After that you are logged in. **Log out** is at the top right.

## 5. Adding an entry

1. Click **Add entry** and choose the craft type.
2. Give a title and fill in the fields. Fields with a red star are required. For a size, type the number and choose the unit (cm, mm, m, in, ft for lengths, g, kg, oz, lb for weights, ml, l for volumes, pcs for a count). For a period, first choose what you know (a year, a range of years, an exact date, a century or "unknown") and then type it.
3. Choose the colors and add tags, separated by commas. The site suggests existing tags while you type. If a new tag looks like a typo of an existing one, the site asks "did you mean ...?".
4. Tell the story of the object.
5. **Whole object or parts?** Choose "By its parts" if the object is a set, and press "Add a part" for each part. A part has its own name, number of pieces, sizes, materials, techniques, tools, colors and patterns. An object can have up to 30 parts.
6. Add one or more photos (JPG or PNG, at most 5 MB each), say what they show and when they were taken. You can also add a link to a video.
7. Put the pin: click on the map or search a place name. The place name is filled in for you.
8. Press **Save entry**.

You can **edit** or **delete** your own entries from the entry page. On the edit page you can also change the text of each photo or delete a photo.

## 6. Defining a new craft type

If no craft type fits, click "define a new craft type" on the Add entry page. Give a name and a short description, and say if the craft is still practiced. Choose a family from the list. If no family fits, type a new family, and a new domain too if you need one, so the list does not limit you. Then add the fields: for each field a name, a data type (measurement, single choice, multiple choices, yes or no, period), a unit for measurements and the allowed values for choices. Press "Add another field" for more rows, up to 60 fields. A panel on the page explains what counts as a craft here. While you type the name, the site shows similar existing types, so the same type is not created twice.

## 7. Comments, stories and saving

- **Comment:** write under an entry of someone else. You cannot comment on your own entry.
- **Tell your story:** if you know the object or one like it, add your own story under the entry (at least 20 characters).
- **Save:** keeps an entry in "Saved entries" on your profile. Only you see this list.

## 8. Reporting wrong data

On an entry, click **Report**, choose what is wrong and explain it in the text box. The report goes only to the admin and changes nothing by itself. You also find "Report" for a craft type and a tag on the search page.

## 9. For the admin

The menu shows **Reports** with the open reports, oldest first. For each report the admin can **hide** the entry (it disappears from the lists, the map and the API), **delete** it, or **dismiss** the report. All open reports about the same thing are closed together. Categories, colors and users are managed in the Django admin at `/admin/`.

## 10. For programmers

The REST API is documented at https://local-art-archive.onrender.com/api/docs/ . Reading needs no account. `https://local-art-archive.onrender.com/export.json` gives all entries in one file.
