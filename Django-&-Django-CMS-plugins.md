# Django & DjangoCMS Apps

Contents

- django-reversion
- django-mptt
- djangocms-file

## django-reversion
### description
Roll back to any point in a model's history. Recover deleted models.
### links
- [github page](https://github.com/etianen/django-reversion)
- [documentation](http://django-reversion.readthedocs.org/en/latest/api.html)

### installation
```
$ pip install django-reversion
```
Add reversion to `INSTALLED_APPS`
```
$ python manage.py migrate
```
### admin integration
```
from reversion.admin import VersionAdmin

class YourModelAdmin(VersionAdmin):
    pass

admin.site.register(YourModel, YourModelAdmin)
```
next:
```
$ python manage.py createinitialrevisions
```

## django-mptt
### description
Modified Preorder Tree Traversal. MPTT is a technique for storing hierarchical data in a database
### links
- [github page](https://github.com/django-mptt/django-mptt)
- [documentation](http://django-mptt.github.io/django-mptt/)

### installation
```
$ pip install django-mptt
```
Add application to `INSTALLED_APPS`
```
INSTALLED_APPS = (
    # ...
    'mptt',
)
```
### set up model
```
from django.db import models
from mptt.models import MPTTModel, TreeForeignKey

class Genre(MPTTModel):
    name = models.CharField(max_length=50, unique=True)
    parent = TreeForeignKey('self', null=True, blank=True, related_name='children', db_index=True)

    class MPTTMeta:
        order_insertion_by = ['name']
```
Now sync database
```
$ python manage.py syncdb
```
### make a View
```
def show_genres(request):
    return render_to_response("genres.html",
        {'nodes':Genre.objects.all()},
        context_instance=RequestContext(request))
```
### the template
```
{% load mptt_tags %}
<ul>
    {% recursetree nodes %}
        <li>
            {{ node.name }}
            {% if not node.is_leaf_node %}
                <ul class="children">
                    {{ children }}
                </ul>
            {% endif %}
        </li>
    {% endrecursetree %}
</ul>
```

## djangocms-file
### description
A file plugin for django CMS
### links
- [github page](https://github.com/divio/djangocms-file)

### installation
```
$ pip install djangocms-file
```
Add `'djangocms_file'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_file': 'djangocms_file.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_file
```

## djangocms-flash
### description
A flash plugin for django CMS
### links
- [github page](https://github.com/divio/djangocms-flash)

### installation
```
$ pip install djangocms-flash
```
Add `'djangocms_flash'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_flash': 'djangocms_flash.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_flash
```

## djangocms-googlemap
### description
A flash plugin for django CMS
### links
- [github page](https://github.com/divio/djangocms-googlemap)

### installation
```
$ pip install djangocms-googlmap
```
Add `'djangocms_googlemap'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_googlemap': 'djangocms_googlemap.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_googlemap
```

## djangocms-inherit
### description
An inherit plugin for django CMS. This plugin will render the plugins from a specified page (and language) in its place.
### links
- [github page](https://github.com/divio/djangocms-inherit)

### installation
```
$ pip install djangocms-inherit
```
Add `'djangocms_inherit'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_inherit': 'djangocms_inherit.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_inherit
```

## djangocms-link
### description
A Link plugin for django CMS.
### links
- [github page](https://github.com/divio/djangocms-link)

### installation
```
$ pip install djangocms-link
```
Add `'djangocms_link'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_link': 'djangocms_link.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_link
```
### settings
If you want to enable the ajax loading:

- run `pip install django-select2`
- Add `'django_select2'` to your `INSTALLED_APPS` settings
- Add `url(r'^select2/', include('django_select2.urls'))`, to your main `urls.py`
### children
This plugin supports child plugins. If you add an other plugin as a child it will take this content instead of the link name as the content of the link.

## djangocms-picture
### description
A picture plugin for django CMS
### links
- [github page](https://github.com/divio/djangocms-picture)

### installation
```
$ pip install djangocms-picture
```
Add `'djangocms_picture'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_picture': 'djangocms_picture.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_picture
```

## djangocms-video
### description
A video plugin for django CMS
### links
- [github page](https://github.com/divio/djangocms-video)

### installation
```
$ pip install djangocms-video
```
Add `'djangocms_video'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_video': 'djangocms_video.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_video
```

## djangocms-teaser
### description
A teaser plugin for django CMS
### links
- [github page](https://github.com/divio/djangocms-teaser)

### installation
```
$ pip install djangocms-teaser
```
Add `'djangocms_teaser'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_teaser': 'djangocms_teaser.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_teaser
```

## djangocms-column
### description
A Multi Column Plugin for django CMS
### links
- [github page](https://github.com/divio/djangocms-column)

### installation
```
$ pip install djangocms-column
```
Add `'djangocms_column'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_column': 'djangocms_column.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_column
```
### usage
There are 2 plugins: MultiColumn and Column The first is MultiColumn that should be added to your placeholder conf. MultiColumn only allows one plugin as a child: the Column plugin. The Column plugin has a parameter width. With this parameter you can control the width of the column.

You can add a new setting to your settings.py called COLUMN_WIDTH_CHOICES

the default is:
```
COLUMN_WIDTH_CHOICES = (
    ('10%', _("10%")),
    ('25%', _("25%")),
    ('33.33%', _('33%')),
    ('50%', _("50%")),
    ('66.66%', _('66%')),
    ('75%', _("75%")),
    ('100%', _('100%')),
)
```
but you can change that to fit your CSS grid framework or other purposes.

## djangocms-style
### description
Allows add CSS styles to other plugins
### links
- [github page](https://github.com/divio/djangocms-style)

### installation
```
$ pip install djangocms-style
```
Add `'djangocms_style'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'djangocms_style': 'djangocms_style.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate djangocms_style
```
### usage
You can define styles in your settings.py:
```
CMS_STYLE_NAMES = (
    ('info', _("info")),
    ('new', _("new")),
    ('hint', _("hint")),
)
```
After that you can place other plugins inside this style plugin. It will create a div with a class that was prior selected around this plugin.

## djangocms-text-ckeditor
### description
Text Plugin for django-cms with CK-Editor
### links
- [github pages](https://github.com/divio/djangocms-text-ckeditor)

### installation
```
$ pip install djangocms-text-ckeditor
```
Add `'djangocms_text_ckeditor'` to `INSTALLED_APPS`
Run
```
$ python manage.py migrate djangocms_text_ckeditor
```

## django-flatblocks
### description
django-flatblocks is a simple application for handling small text-blocks on websites. Think about it like django.contrib.flatpages just not for a whole page but for only parts of it, like an information text describing what you can do on a site.
### links
- [github page](https://github.com/zerok/django-flatblocks)

### installation
1. `$ pip install djangocms-flatblocks`
2. add `'djangocms_text_ckeditor'` to `INSTALLED_APPS`
3. `$ python manage.py syncdb`

## django-endless-pagination
### description
Django pagination tools supporting Ajax, multiple and lazy pagination, Twitter-style and Digg-style pagination. This is the official Git repository
### links
- [github page](https://github.com/frankban/django-endless-pagination)
- [documentation](http://django-endless-pagination.readthedocs.org/en/latest/)

### installation
1. `$ pip install django-endless-pagination`
2. add request context processor to `settings.py`
3. add `'endless_pagination'` to `INSTALLED_APPS`
### basic example
```
{% load endless %}

{% paginate entries %}
{% for entry in entries %}
    {# your code to show the entry #}
{% endfor %}
{% show_pages %}
```

## django-select2
### description
The jQuery replacement for select boxes. Select2 gives you a customizable select box with support for searching, tagging, remote data sets, infinite scrolling, and many other highly used options.
### links
- [github page](https://github.com/applegrew/django-select2)
- [documentation](http://django-select2.readthedocs.org)

### installation
1. `$ pip install django_select2`
2. add `'django_select2'` to `INSTALLED_APPS`
3. add this line to your `urlconf` if you use any 'Auto' fields. `url(r'^select2/', include('django_select2.urls')),`

## cmsplugin-htmlsitemap
### description
This is an HTML sitemap plugin for Django CMS (3)
### links
- [github page](https://github.com/raphaa/cmsplugin-htmlsitemap)

### installation
1. `$ pip install cmsplugin-htmlsitemap`
2. add `'cmsplugin_htmlsitemap'` to `INSTALLED_APPS`
3. `$ python manage.py syncdb`

## pytils
### description
Pytils is a Russian-specific string utils (transliteration, numeral is words, russian dates, etc)
### links
- [github page](https://github.com/j2a/pytils)
- [documentation](https://github.com/j2a/pytils/blob/master/doc/README.rus.txt)

## django-filter
### description
A generic system for filtering Django QuerySets based on user selections
### links
- [github page](https://github.com/alex/django-filter)
- [documentation](https://django-filter.readthedocs.org)

### installation
`$ pip install django-filter`
### usage
Models
```
import django_filters

class ProductFilter(django_filters.FilterSet):
    class Meta:
        model = Product
        fields = ['name', 'price', 'manufacturer']
```
Views
```
def product_list(request):
    filter = ProductFilter(request.GET, queryset=Product.objects.all())
    return render_to_response('my_app/template.html', {'filter': filter})
```
Django-filters additionally supports specifying FilterSet fields using a dictionary to specify filters with lookup types
```
import django_filters

class ProductFilter(django_filters.FilterSet):
    class Meta:
        model = Product
        fields = {'name': ['exact', 'icontains'],
                  'price': ['exact', 'gte', 'lte'],
                 }
```

## django-sekizal
### description
Django Template Blocks with extra functionality

Sekizai means “blocks” in Japanese, and that’s what this app provides. A fresh look at blocks. With django-sekizai you can define placeholders where your blocks get rendered and at different places in your templates append to those blocks. This is especially useful for css and javascript. Your sub-templates can now define css and Javascript files to be included, and the css will be nicely put at the top and the Javascript to the bottom, just like you should. Also sekizai will ignore any duplicate content in a single block.
### links
- [github page](https://github.com/ojii/django-sekizai)
- [documentation](http://django-sekizai.rtfd.org)

### installation
1. `$ pip install django-sekizal`
2. add `'sekizal'` to `INSTALLED_APPS`
3. - use `sekizai.context.SekizaiContext` when rendering your templates

## django-appconf
### description
A helper class for handling configuration defaults of packaged Django apps gracefully
### links
- [github page](https://github.com/django-compressor/django-appconf)
- [documentation](http://django-appconf.readthedocs.org)

### usage
Say you have an app called myapp with a few defaults, which you want to refer to in the app's code without repeating yourself all the time. appconf provides a simple class to implement those defaults. Simply add something like the following code somewhere in your app files:
```
from appconf import AppConf

class MyAppConf(AppConf):
    SETTING_1 = "one"
    SETTING_2 = (
        "two",
    )
```

## cmsplugin-filer
### description
django-filer cms plugins for django-cms. A set of cms plugins that replace the plugins shipped with django-cms with versions that use file fields from django-filer
### links
- [github page](https://github.com/divio/cmsplugin-filer)

### installation
```
$ pip install cmsplugin-filer
```
Add `'cmsplugin_filer'` to `INSTALLED_APPS`
If using Django 1.6 and South < 1.0.2 add `'cmsplugin_filer': 'cmsplugin_filer.south_migrations'`, to `SOUTH_MIGRATION_MODULES` (or define `SOUTH_MIGRATION_MODULES` if it does not exists)
```
$ python manage.py migrate cmsplugin_filer
```

## djangocms-ckeditor-filer
### description
This is the bastard lovechild of djangocms-text-ckeditor and django-ckeditor-filer. Use this in your DjangoCMS 3 project to insert and edit images in CKEditor using filer, without having to use DjangoCMS's plugin system.
### links
- [github page](https://github.com/igloox/djangocms-ckeditor-filer)

## djangorestframework
### description
a powerful and flexible toolkit for building Web APIs
### links
- [site](http://www.django-rest-framework.org/)

### installation
1. `$ pip install djangorestframework`
2. add `'rest_framework'` to `INSTALLED_APPS`
3. add to root `urls.py` this - `url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))`

## aldryn-search
### description
Haystack 2.0 search index for django CMS
### links
- [github](https://github.com/aldryn/aldryn-search)

### installation
1. `$ pip install aldryn-search`
2. add `'aldryn_search'` to `INSTALLED_APPS`

## xhtml2pdf
### description
HTML/CSS to PDF converter based on Python
### links
- [github](https://github.com/xhtml2pdf/xhtml2pdf)
- [documentation](https://github.com/xhtml2pdf/xhtml2pdf/blob/master/doc/usage.rst)

## reportlab
### description
It allows rapid creation of rich PDF documents, and also creation of charts in a variety of bitmap and vector formats. 
### links
- [bitbucket](https://bitbucket.org/rptlab/reportlab)
### installation
`$ pip install reportlab`

## cssutils
### description
### links
- [bitbucket](https://bitbucket.org/cthedot/cssutils)
- [documentation](https://pythonhosted.org/cssutils/)

### installation
`$ pip install cssutils`
### example
```
# -*- coding: utf-8 -*-
import cssutils

css = u'''/* a comment with umlaut &auml; */
     @namespace html "http://www.w3.org/1999/xhtml";
     @variables { BG: #fff }
     html|a { color:red; background: var(BG) }'''
sheet = cssutils.parseString(css)

for rule in sheet:
    if rule.type == rule.STYLE_RULE:
        # find property
        for property in rule.style:
            if property.name == 'color':
                property.value = 'green'
                property.priority = 'IMPORTANT'
                break
        # or simply:
        rule.style['margin'] = '01.0eM' # or: ('1em', 'important')

sheet.encoding = 'ascii'
sheet.namespaces['xhtml'] = 'http://www.w3.org/1999/xhtml'
sheet.namespaces['atom'] = 'http://www.w3.org/2005/Atom'
sheet.add('atom|title {color: #000000 !important}')
sheet.add('@import "sheets/import.css";')

# cssutils.ser.prefs.resolveVariables == True since 0.9.7b2
print sheet.cssText
```
results in:
```
@charset "ascii";
@import "sheets/import.css";
/* a comment with umlaut \E4  */
@namespace xhtml "http://www.w3.org/1999/xhtml";
@namespace atom "http://www.w3.org/2005/Atom";
xhtml|a {
    color: green !important;
    background: #fff;
    margin: 1em
    }
atom|title {
    color: #000 !important
    }
```

## cssselect
### description
CSS selectors for python
### links
- [pythonhosted](https://pythonhosted.org/cssselect/)

## whoosh
### description
[link](http://www.arnebrodowski.de/blog/add-full-text-search-to-your-django-project-with-whoosh.html)

## python-memcached
### description
A python memcached client library
### links
- [github](https://github.com/linsomniac/python-memcached)

## pyjade
### description
Jade syntax adapter for Django, Jinja2 and Mako templates
###links
- [github](https://github.com/SyrusAkbary/pyjade)
