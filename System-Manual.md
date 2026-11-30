This page is for people who want to install, run or deploy the Local Art Archive. The live site is https://local-art-archive.onrender.com

How to use the site is on the [User Manual](User-Manual) page.

## 1. What you need

- Python 3.12
- Git
- Docker Desktop (Docker Engine with Compose v2), only if you want to run it with Docker and PostgreSQL

## 2. Run it on your computer (SQLite)

```bash
git clone https://github.com/bparlaker/cmpe-git-practice.git
cd cmpe-git-practice
pip install -r requirements.txt
python manage.py migrate
python manage.py load_initial_data
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000

What each command does:

- `migrate` creates the database tables. Without `DATABASE_URL` the project uses a SQLite file (`db.sqlite3`).
- `load_initial_data` adds the category tree, the 13 colors, the predefined tags and 4 craft types (Kilim, Ebru, Çini, Miniature). It is safe to run it again, it does not make duplicates.
- `createsuperuser` makes an admin account. The admin sees the report queue and the Django admin at `/admin/`.

## 3. Run it with Docker (app + PostgreSQL)

```bash
docker compose up --build
```

Then open http://localhost:8000

- `docker-compose.yml` starts two containers: `db` (PostgreSQL 16) and `web` (my Django app).
- The web container waits until the database is ready (healthcheck), then runs `migrate`, `load_initial_data` and the server.
- Uploaded photos are saved in the PostgreSQL database (see `archive/storage.py`), so they stay when the container is removed.

To make an admin account inside the container:

```bash
docker compose exec web python manage.py createsuperuser
```

## 4. Settings (environment variables)

- `SECRET_KEY`: Django's secret key. On my computer there is a default, on Render it is generated.
- `DEBUG`: `True` on my computer, `False` on Render.
- `DATABASE_URL`: the PostgreSQL address. Without it the project uses SQLite.
- `RENDER_EXTERNAL_HOSTNAME`: set by Render, I add it to the allowed hosts.
- `DJANGO_SUPERUSER_USERNAME`, `DJANGO_SUPERUSER_EMAIL`, `DJANGO_SUPERUSER_PASSWORD`: only on Render, `build.sh` makes the admin account from them.

## 5. Deploy on Render

The repository has a Render blueprint (`render.yaml`). It creates a free web service and a free PostgreSQL database.

1. Log in to render.com with GitHub.
2. Click **New > Blueprint** and choose this repository.
3. Click **Apply**. Render runs `build.sh`: install packages, collect static files, migrate, load the initial data.
4. The free plan has no shell, so the admin account is made by `build.sh`. In the web service, open **Environment** and add `DJANGO_SUPERUSER_USERNAME`, `DJANGO_SUPERUSER_EMAIL` and `DJANGO_SUPERUSER_PASSWORD`. Save, and Render builds again and creates the admin. The password is only in Render, never in the code.

Every push to `main` deploys again automatically.

## 6. The API

- Swagger UI: https://local-art-archive.onrender.com/api/docs/ (on your computer: http://127.0.0.1:8000/api/docs/)
- OpenAPI schema: `/api/schema/`
- Everyone can read the entries, craft types, categories and tags. Writing a comment needs a login (the website session, or `curl -u username:password`).
- The code is in `archive/api.py` and `archive/serializers.py`. Examples are in the [MVP report](https://github.com/bparlaker/cmpe-git-practice/blob/main/reports/m2_parlaker.md#5-api-documentation).

## 7. Tests

```bash
python manage.py test
```

- The tests are in `archive/tests.py`. They cover units, sign up, adding a kilim, similar names, craft types, tags, search, editing, reports, the JSON export, comments, hidden entries and the API.
- GitHub Actions runs the same tests on every push and pull request (`.github/workflows/tests.yml`). A red X on a pull request means a test failed.

## 8. Where the code is

- `localart/`: settings and the main URLs
- `archive/models.py`: the data model (see [Domain Model](Domain-Model))
- `archive/forms.py`: the forms, also the dynamic entry form built from the craft type fields
- `archive/views.py`: the pages
- `archive/api.py` and `archive/serializers.py`: the REST API
- `archive/storage.py`: saves uploaded photos in the database
- `archive/units.py`: unit conversion to the base units (cm, g)
- `archive/similar.py`: the "similar name" check (edit distance)
- `archive/management/commands/load_initial_data.py`: the start data
- `templates/` and `static/`: HTML, CSS and JavaScript (map picker, tag suggestions)

## 9. Known limits

- Uploaded photos are saved in the database, because the free Render plan resets the server's disk when the service sleeps or deploys again. This is fine for a class project with a few photos. A big site would use a storage service like Amazon S3.
- The free Render service sleeps after some time without visitors. The first page after that can take about a minute.
- The place search uses the free Nominatim service of OpenStreetMap, so it should not be used for many searches per second.
