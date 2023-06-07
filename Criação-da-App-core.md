No terminal, dentro da pasta **urbansig** digite:

```
python ../manage.py startapp core
```

Registre a app no arquivo `settings.py`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # GeoDjango
    'django.contrib.gis',
    # Apps
    'urbansig.core',
]

```

Altere o arquivo `core/apps.py` colocando o nome do projeto antes da app:

```python
from django.apps import AppConfig

class CoreConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'urbansig.core'
```

Altere o arquivo urls.py do projeto:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('', include('urbansig.core.urls')),
    path('admin/', admin.site.urls),
]
```

Em seguida, na app `core`, crie o arquivo `urls.py`:

```python
from django.urls import path

from . import views as v

app_name = 'core'

urlpatterns = [
    path('', v.index, name='index'),
]
```

Vamos agora criar a `view` `index`:

```python
from django.shortcuts import render


def index(request):
    return render(request, 'core/index.html')
```


Dentro da pasta core, cria uma pasta chamada `templates`, em seguida, dentro dela, crie uma com o nome `core`. Adicione dentro desta pasta o arquivo `index.html`:

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>UrbanSIG</title>
</head>
<body>
<h1>UrbanSIG</h1>
</body>
</html>
```

Verifique se a página index rodou no browser:

```
python manage.py runserver
```

