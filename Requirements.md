# Requirements

**How to read this page**

- Every requirement has an ID (for example **FR-3.2**). Issues, use cases and user stories refer to these IDs.
- Priority uses **MoSCoW**: **Must** have, **Should** have, **Could** have (only if time allows).
- Main idea from class: every craft entry is entered as **structured data** through the fields of its **craft type**, not as free text. See [[Domain Model]].

## 1. Functional requirements

### 1.1 User accounts

- **FR-1.1** A visitor can register with a username, an e-mail address and a password. *(Must)*
- **FR-1.2** A registered user can log in and log out. *(Must)*
- **FR-1.3** Each user has a profile page that lists their craft entries and the craft types they defined. *(Should)*

### 1.2 Categories and craft types

- **FR-2.1** The system has a category tree with 3 levels: Domain > Family > Craft Type. The admin manages levels 1 and 2. *(Must)*
- **FR-2.2** The system comes with predefined craft types (at least Kilim, Ebru, Çini and Miniature). Each has a set of attribute definitions. *(Must)*
- **FR-2.3** A registered user can define a new craft type: its name, a description, an optional family (level 2 category) and its attribute definitions, as many as it needs. If no family fits, the user can type a new family, and a new domain for it. A type without a family is listed under "Other crafts". The page explains what counts as a craft. *(Should)* *(changed for the final release)*
- **FR-2.4** Each attribute definition has a name, a data type (measurement, single choice, multiple choice, year or period, yes or no), a unit for measurements, a list of allowed values for choices, and a required flag. There is no free text data type. *(Must)* *(changed for the final release)*
- **FR-2.5** While a user types a new craft type name, a new family name or an attribute name, the system suggests existing names that differ by at most 2 letters (ignoring case and Turkish characters), to avoid duplicates. *(Should)*
- **FR-2.6** A craft type says if the craft is still made today (yes, only by a few masters, no, unknown). *(Could)* *(new in the final release)*

### 1.3 Craft entries

- **FR-3.1** A logged-in user can add a craft entry by choosing a craft type and filling in that type's attributes. Required attributes must be filled. *(Must)*
- **FR-3.2** A user cannot add extra fields to an entry. Only the attributes defined by the craft type are shown; new fields can only be added by defining or editing a craft type (FR-2.3). *(Must)*
- **FR-3.3** Measurements are entered with a unit from an allowed list: mm, cm, m, inch, foot for lengths, g, kg, ounce, pound for weights, ml, litre for volumes, and a plain count. The system stores a base unit and converts for display. *(Must)* *(more units in the final release)*
- **FR-3.4** An entry can have multiple colors (from a fixed palette) and multiple patterns (from the craft type's pattern list). *(Must)*
- **FR-3.5** Background information is structured: making technique, materials, culture or community, production period and use are chosen from lists or entered as measurements or periods. A period is a year, a range of years, an exact date, a century or "unknown". *(Must)* *(changed for the final release)*
- **FR-3.6** The only free text of an entry is its personal story. Who made the object is a choice ("Made by"), not a name typed as text. *(Must)* *(changed for the final release)*
- **FR-3.7** An entry can have images (optional). Under the first image, the key attributes (size, colors, material, production place) are shown as a caption. Without an image the caption is shown under a "no photo yet" box. Each image has a text that says what it shows, the date it was taken and, when it is not the user's own photo, its author, licence and source. Images can be opened and zoomed. *(Should)* *(changed for the final release)*
- **FR-3.8** A user can edit or delete only their own entries. *(Must)*
- **FR-3.9** Everyone can view an entry's detail page. *(Must)*
- **FR-3.10** An entry can be described as one object or by its parts. Each part has a name, a piece count, its own dimensions (width, length, depth, diameter, stored in cm), materials, techniques, tools, colors and patterns. Materials, techniques and tools come from lists that users can extend. *(Should)* *(new in the final release)*
- **FR-3.11** An entry can have a link to a video of the object or of how it is made. *(Could)* *(new in the final release)*
- **FR-3.12** Numbers can be typed with a decimal point or a decimal comma. *(Should)* *(new in the final release)*

### 1.4 Tags

- **FR-4.1** The system has a list of predefined tags. *(Must)*
- **FR-4.2** A user can add a new tag if no existing tag fits. *(Should)*
- **FR-4.3** While typing a tag, the system suggests existing tags and offers a spelling correction ("Did you mean ...?"). *(Should)*

### 1.5 Location

- **FR-5.1** A user sets the production place of an entry by placing a pin on a map or by searching a place name. *(Must)*
- **FR-5.2** Everyone can see entries on a map and open one by clicking its pin. *(Should)*
- **FR-5.3** When the user puts the pin by clicking on the map, the place name is filled in from the map. The coordinates are always stored, so the entry stays in the right place if a place name changes. *(Could)* *(new in the final release)*

### 1.6 Browsing and search

- **FR-6.1** Users can browse entries through the category tree. *(Must)*
- **FR-6.2** Users can filter entries by attribute values, for example a color, a pattern, a size range in any unit or a range of years, and by the material, technique or tool of a part. *(Should)* *(changed for the final release)*
- **FR-6.3** Users can search entries by keyword. The keyword looks in titles, craft type names, places, stories, every field value, tags, colors and parts. Every word must be found. *(Must)* *(changed for the final release)*
- **FR-6.4** Users can search by location: by a place name, and by an area of the map (only the entries whose pin is inside the visible area). *(Should)* *(new in the final release)*
- **FR-6.5** On an entry page, each choice value, color and the place is a link to the other entries with the same value (related search). The page also shows other entries of the same craft type. *(Could)* *(new in the final release)*
- **FR-6.6** Users can compare two entries of the same craft type side by side, field by field. *(Could)* *(new in the final release)*

### 1.7 Reporting and moderation

- **FR-7.1** A logged-in user can report an entry, a craft type or a tag as wrong or meaningless, choosing a reason from a list and explaining it in a text box. *(Must)* *(changed for the final release)*
- **FR-7.2** Reports go only to the admin. They are not shown publicly and do not change the content automatically. *(Must)*
- **FR-7.3** The admin can review a report and then edit, hide or delete the reported content, or dismiss the report. *(Must)*

### 1.8 Community

- **FR-8.1** Logged-in users can comment on an entry of someone else. A user cannot comment on their own entry. The author or the admin can delete a comment. *(Could, done at the MVP)* *(changed for the final release)*
- **FR-8.2** Logged-in users can add their own story to an entry of someone else. All stories are listed on one page. The author or the admin can delete a story. *(Should)* *(new in the final release)*
- **FR-8.3** A logged-in user can save entries and find them on their own profile. Only the user sees this list. *(Could)* *(new in the final release)*

### 1.9 API

- **FR-9.1** A REST API gives the entries, craft types, categories and tags as JSON, with the same filters as the search page (FR-6.2 to FR-6.4). Logged-in users can add comments and stories and save entries through the API. The API is documented with Swagger UI. *(Should)* *(new in the final release)*

## 2. Non-functional requirements

- **NFR-1** The site is deployed and can be reached from a public URL. *(Must)*
- **NFR-2** Pages work on desktop and mobile browsers. *(Must)*
- **NFR-3** Passwords are stored hashed. *(Must)*
- **NFR-4** Images must be JPG or PNG and at most 5 MB. *(Should)*
- **NFR-5** The app runs locally with Docker by following the README. *(Should)*
- **NFR-6** 95% of main page loads finish in under 3 seconds, measured with the browser's network tab. *(Could)*
- **NFR-7** Core features have automated tests. *(Should)*
- **NFR-8** All entry data except the personal story is stored in structured, machine-readable form and can be exported as JSON. *(Should)*

## 3. Requirement validation

Validation asks: *are we writing the right thing?* I checked two things:

1. Is every requirement linked to a use case, a user story and, if possible, a mockup?
2. Is every requirement clear, testable and free of contradictions?

### 3.1 Traceability

1. **FR-1.1 to FR-1.3** (accounts): UC-01, US-01
2. **FR-2.1, FR-2.2** (categories, predefined types): UC-02, UC-04, US-02, US-07, mockup M1
3. **FR-2.3 to FR-2.5** (user-defined craft types): UC-07, US-05, mockup M3
4. **FR-3.1 to FR-3.6** (structured entry): UC-04, US-02, mockup M1
5. **FR-3.7, FR-3.9** (entry detail and caption): UC-05, US-04, mockup M2
6. **FR-3.8** (edit or delete own entry): UC-06, no user story yet
7. **FR-4.1 to FR-4.3** (tags): UC-08, US-06, mockup M1
8. **FR-5.1, FR-5.2** (location): UC-04, UC-05, US-03, US-04, mockups M1 and M2
9. **FR-6.1 to FR-6.3** (browse and search): UC-02, UC-03, US-07, US-08
10. **FR-7.1 to FR-7.3** (reporting): UC-09, UC-10, US-09, US-10, mockup M2
11. **FR-8.1** (comments): no use case, no user story

### 3.2 Problems found and fixes

1. **FR-2.5 was vague** ("similar names" by what rule?). Fixed: names that differ by at most 2 letters, ignoring case and Turkish characters.
2. **NFR-6 was not measurable** ("normal connection"). Fixed: 95% of page loads under 3 seconds, measured with the browser's network tab.
3. **FR-2.3 and FR-3.2 looked like a contradiction** (users can define fields, but cannot add fields). Fixed: new fields are added only in a craft type definition, never in an entry.
4. **FR-3.8 has no user story.** It is small and not part of the prototype, so the story will be written later.
5. **FR-8.1 (comments) has no use case.** It stays a *Could*; it may be out of scope this term.

## 4. Changelog

**Milestone 2 (MVP, 30 Nov)**

1. **FR-2.4:** the data type "location" is removed, because the production place is already the map pin of every entry (FR-5.1). The new type "short text" (max 100 characters) is for names like the maker or the artist.
2. **FR-3.6:** the short text type is a small exception for names. The personal story is still the only long free text.
3. **FR-3.7:** images are optional. Many people have no good photo of an old object, and a required photo stopped them from adding it.
4. **FR-8.1:** comments are done, although they were a *Could*.
5. **New:** a REST API with Swagger documentation (supports NFR-8). The status of every requirement is in the [MVP report](https://github.com/bparlaker/cmpe-git-practice/blob/main/reports/m2_parlaker.md#4-requirement-status).

### Final release (after the MVP demo on 01.12)

The changes come from the feedback in the MVP demo and from ideas I noted in the other demos. The reasons are in the [milestone review](https://github.com/bparlaker/cmpe-git-practice/blob/main/reports/m2_parlaker.md#8-milestone-review) and in [docs/design.md](https://github.com/bparlaker/cmpe-git-practice/blob/main/docs/design.md), section 6.

1. **FR-2.4, FR-3.6:** the "short text" data type is removed. The demo asked why the maker is free text, and it was right: it brought free text back. "Made by" is now a choice, old values were mapped by a migration.
2. **FR-2.3:** a craft type does not need a family any more, because not every craft fits one.
3. **FR-3.10 (new):** parts. A set, a costume or a tent cannot be described with one set of dimensions.
4. **FR-3.7, FR-3.11 (new):** a text, a date and a credit for each photo, zoom, and a video link.
5. **FR-3.12 (new):** the decimal comma, found in the user tests.
6. **FR-6.3 to FR-6.5:** search by place and by map area, and related search from the values of an entry.
7. **FR-7.1:** a report has a text box. Both user testers and the demo asked for it.
8. **FR-8.1 to FR-8.3:** no comments on your own entry, stories of other users, saved entries.
9. **FR-2.6 (new):** "is this craft still made today?".
10. **FR-9.1 (new):** the API is now a requirement of its own, with the filters and the write endpoints of the final release.
11. **FR-2.3:** a new craft type can get a new family and a new domain, and as many fields as it needs (code freeze, PR #63).
12. **FR-3.3:** more units: inch, foot, ounce, pound, ml, litre and a plain count (PR #63).
13. **FR-3.5:** the production period is structured and can be filtered by years (PR #63).
14. **FR-3.10:** parts also have tools (PR #63).
15. **FR-6.2, FR-6.3:** the keyword looks in every field value, the parts, tags and colors, and there are filters for the material, technique and tool of a part (PR #63).
16. **FR-6.6 (new):** compare two entries side by side (PR #63).
17. **Not done:** follow, timeline and notifications, a region instead of one exact pin, a Turkish interface, and free text fields for cultural information (they would break FR-3.6).

The status of every requirement at the end of the project is in the [final report](https://github.com/bparlaker/cmpe-git-practice/blob/main/deliverables/final_report_parlaker.pdf), section 7. Two are not completed: FR-2.5 for attribute names (the check works for craft type and family names), and NFR-5 (the Docker files were never run).

## Related pages

- [[Domain Model]]: categories, craft types, attributes and the Kilim example
- [[Use Cases]]: use cases, diagrams and user stories
- [[Mockups]]: 3 screens
