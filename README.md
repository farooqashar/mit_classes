# mit_classes
Website: https://hidden-plateau-35119.herokuapp.com/
MIT Classes Django Site

## Running locally

1. Create a virtual environment: `python3 -m venv venv` and activate it.
2. Install the requirements: `pip install -r requirements.txt`.
3. Set `SECRET_KEY` to a long random string, for example `export SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_urlsafe(50))')"`.
4. Create the local database: `python manage.py migrate`.
5. Start the site: `python manage.py runserver`.

In production, set `SECRET_KEY` as a Heroku config var. The database comes from `DATABASE_URL`.
