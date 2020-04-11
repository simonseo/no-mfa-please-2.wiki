# Troubleshooting Django

## The included URLconf does not appear to have any patterns in it
```py3
django.core.exceptions.ImproperlyConfigured: 
The included URLconf 'mfa_mirror.urls' does not appear to have any patterns in it. 
If you see valid patterns in the file then the issue is probably caused by a circular import.
```
If you see this error, it could also be because you're importing a non-existent library.
For example, Six (`from django.utils import six`) seems to have been deprecated but I was importing it from a module that was then imported into `views.py`. Without the module there were no errors.

You might need to re-run `python manage.py runserver` to see the effect.