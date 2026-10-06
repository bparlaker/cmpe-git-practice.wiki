# Requirements

**How to read this page**

- Every requirement has an ID (for example **FR-2.1**). Issues refer to these IDs.
- Priority uses **MoSCoW**: **Must** have, **Should** have, **Could** have (only if time allows).

## 1. Functional requirements

### 1.1 User accounts

- **FR-1.1** A visitor can **register** with a username, an e-mail address and a password. *(Must)*
- **FR-1.2** A registered user can **log in** and **log out**. *(Must)*
- **FR-1.3** Each user has a simple **profile page** that lists the artworks they added. *(Should)*

### 1.2 Artworks

- **FR-2.1** A logged-in user can **add an artwork** with a title, art form, description, photo and location (city and district). Artist name, year or era, and tags are optional. *(Must)*
- **FR-2.2** A user can **edit or delete** only their **own** artworks. *(Must)*
- **FR-2.3** Everyone can see a **list of artworks** (newest first) and an **artwork detail page**. *(Must)*
- **FR-2.4** Art forms (ebru, çini, kilim, miniature and so on) come from a **fixed list** that the admin manages. *(Must)*

### 1.3 Discovering

- **FR-3.1** Users can **search** artworks by keyword in the title, description and tags. *(Must)*
- **FR-3.2** Users can **filter** artworks by art form and by city. *(Should)*
- **FR-3.3** Users can see artworks on a **map** and open one by clicking its marker. *(Should)*
- **FR-3.4** Clicking a **tag** shows all artworks with that tag. *(Could)*

### 1.4 Community

- **FR-4.1** Logged-in users can **comment** on an artwork. *(Should)*
- **FR-4.2** Logged-in users can **like and save** artworks. *(Could)*

### 1.5 Administration

- **FR-5.1** An admin can **remove** artworks or comments that are inappropriate. *(Must)*
- **FR-5.2** Users can **report** an artwork or a comment to the admin. *(Could)*

## 2. Non-functional requirements

- **NFR-1** The site is **deployed** and can be reached from a public URL. *(Must)*
- **NFR-2** Pages work on **desktop and mobile** browsers. *(Must)*
- **NFR-3** Passwords are **stored hashed**, never as plain text. *(Must)*
- **NFR-4** Uploaded images must be JPG or PNG and at most **5 MB**. *(Should)*
- **NFR-5** The app can be run locally with **Docker** by following the README. *(Should)*
- **NFR-6** Main pages load in under **3 seconds** on a normal connection. *(Could)*
- **NFR-7** Core features have **automated tests**. *(Should)*

## 3. Data (first draft)

**3.1 Entities and their main fields**

1. **User**: username, e-mail, hashed password, date joined
2. **ArtForm**: name (for example *Ebru*), short description
3. **Artwork**: title, description, image, art form, artist name, year or era, city, district, latitude, longitude, owner, created at
4. **Tag**: name
5. **Comment**: text, author, artwork, created at

**3.2 Relationships**

- One user can add many artworks.
- Each artwork belongs to one art form.
- One artwork can have many comments, and each comment is written by one user.
- Artworks and tags have a many-to-many relationship.

## 4. Open questions

1. Should the location be typed in or picked on a map? For now the user types a city; map picking can come later.
2. Do artworks need approval before they are published? For now no; the admin removes bad content afterwards (FR-5.1).
3. Which language is the UI in? English for now.

*These requirements will change as the project goes on. Changes are tracked in the wiki history.*
