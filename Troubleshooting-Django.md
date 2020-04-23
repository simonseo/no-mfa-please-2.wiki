

## The included URLconf does not appear to have any patterns in it
```
django.core.exceptions.ImproperlyConfigured: 
The included URLconf 'mfa_mirror.urls' does not appear to have any patterns in it. 
If you see valid patterns in the file then the issue is probably caused by a circular import.
```
This is the most common error message. Unfortunately it doesn't tell you much.

- it could be, as the message says, due to a circular import.
- it could be because of typos in url-unrelated/import-unrelated sections that weren't caught by linters
- it could also be because you're importing a non-existent library. For example, Six (`from django.utils import six`) seems to have been deprecated but I was importing it from a module that was then imported into `views.py`. Without the module there were no errors.
- You might need to re-run `python manage.py runserver` after making changes to see the effect.

## Unable to find zbar shared library
> The zbar DLLs are included with the Windows Python wheels. On other operating systems, you will need to install the zbar shared library.
> Mac OS X:
> ```
> brew install zbar
> ```
> Linux:
> ```
> sudo apt-get install libzbar0
> ```
> Source: https://pypi.org/project/pyzbar/

## Server Error 400
NGINX is running but Gunicorn/Django is complaining. 

- Could be because ALLOWED_HOSTS isn't set up properly. Don't include the protocol. Use list of strings that look like `.example.com` to allow subdomains. Don't add a trailing slash.

## Server Error 500
NGINX is running but Gunicorn/Django is complaining. 

- Could be because you didn't run `./manage.py migrate` after changing settings files

## Gunicorn using wrong Python version
- Try adding `--pythonpath "/home/ubuntu/no-mfa-please-2/venv/"` to Gunicorn option
- Try activating virtual environment

## Gunicorn can't find SECRET_KEY
- `.env` files are being read in by `manage.py`. This means while `manage.py` can read .env files, Gunicorn cannot (in our current setup). Provide the option `--env SECRET_KEY=somevalue` when running Gunicorn in development or set SECRET_KEY as an env variable some other way.

## NGINX alias or root not working/ Static files not serving
- Check that you understand `STATIC_ROOT`, `STATICFILES_DIRS`, `STATIC_URL` settings and that they are properly configured.
- Check that `django.contrib.staticfiles` is added to `INSTALLED_APPS`.
- Check that you have run `./manage.py collecstatic`
- Check that `BASE_DIR` points to the right location. It should be equal to where `manage.py` is.
- Try using absolute path in NGINX configuration. Don't use `~` as shorthand for home.
