The internationalization of Amadeus allows the same content to be made available in different languages and formats according to user preference, without the need to restructure or rewrite the application.

It's important to understand that Amadeus plays content according to your browser's configuration. In the absence of translation, content will be provided by default in English.

## Dependencies
To use internationalization, you need to add labels to Python codes and templates. These labels will mark the texts that should be translated or not.

Once tagged, you can generate translation files. These files allow translators to fill in the appropriate translation for each field.

The internationalization system is active by default. In case of optimizations, you can deactivate it in the file _/amadeuslms/amadeus/settings.py_ and modify to ```USE_I18N = False```

## How to use

* **Adding labels to Python code**

To demarcate which text should be translated in the Python code, we use the function `ugettext_lazy` , imported from `django.utils.translation`. It is a common practice to use the alias `_` when importing, to make writing easier. The function `ugettext_lazy` can be used to translate constants and variables in both models and views, as in the following example:

```python
1 from django.db import models
2 from django.utils.translation import ugettext_lazy as _
3 
4 class MyThing(models.Model):
5     name = models.CharField(help_text=_('This is the help text'))
```


* **Adding labels to the template**

Templates are marked by template tags. The first template tag is `{% load i18n %}` and should be inserted at the top of each template which must be translated, even though this template inherits from a template that already has the tag.

Then, each term that must be translated must have the template tag `{% trans %}`, such as:

```python
1 <title>{% trans "This is the title." %}</title>
2 <title>{% trans myvar %}</title>
```
The template tag `{% trans %}` can be inserted in constant or variable values. 


* **Generating Translation Files**

To generate the translation files, simply run through the root directory the command: 
```shell
$ django-admin makemessages -l pt_BR
``` 
Where "pt_BR" is the Is the desired language to get the translation. As a result, within each Amadeus app the file `locale/pt_BR/LC_MESSAGES/django.po` will be generated. 

* **Translating**

Each file `locale/pt_BR/LC_MESSAGES/django.po` contains a header beginning with '#', then some information about the file version and the responsible translator. Finally, each line contains the following sequence:
```python
1 #:origin directory
2 msgid:"Some phrase"
3 msgstr:""
```

Where **'#'** corresponds to the source location of the file, **'msgid'** is the original message to be translated and **'msgstr'** is the referring translation in that language. Just add the translation between the quotes from line 3.

* **Updating the translation files** 

If new labels are added after the initial translation file is generated, the command responsible for reexamining all Python and Template codes must be run(inside each app) looking for new labels and updates:

```shell
$ django-admin makemessages -a
``` 

* **Completing the translation process**

After all modifications and edits are completed, it is necessary to run the command responsible for compiling the changes made, in order to make the translation process more efficient:

```shell
$ django-admin compilemessages
``` 

After all this process, the translations are ready to use! 

## Example

```python
1 # SOME DESCRIPTIVE TITLE.
2 # Copyright (C) YEAR THE PACKAGE'S COPYRIGHT HOLDER
3 # This file is distributed under the same license as the PACKAGE package.
4 # FIRST AUTHOR <EMAIL@ADDRESS>, YEAR.
5 #
6 #, fuzzy
7 msgid ""
8 msgstr ""
9 "Project-Id-Version: PACKAGE VERSION\n"
10 "Report-Msgid-Bugs-To: \n"
11 "POT-Creation-Date: 2016-10-26 14:47-0300\n"
12 "PO-Revision-Date: YEAR-MO-DA HO:MI+ZONE\n"
13 "Last-Translator: FULL NAME <EMAIL@ADDRESS>\n"
14 "Language-Team: LANGUAGE <LL@li.org>\n"
15 "Language: \n"
16 "MIME-Version: 1.0\n"
17 "Content-Type: text/plain; charset=UTF-8\n"
18 "Content-Transfer-Encoding: 8bit\n"
19 "Plural-Forms: nplurals=2; plural=(n > 1);\n"
20 
21 #: files/forms.py:12 files/forms.py:29
22 msgid "File too large (Max 10MB)"
23 msgstr "Arquivo muito grande (máximo de 10MB)"
24 
25 #: files/models.py:20
26 msgid "Professors"
27 msgstr "Professores"
28 
29 #: files/models.py:21
30 msgid "Description"
31 msgstr "Descrição"
32 
33 #: files/models.py:22 files/models.py:27
34 msgid "File"
35 msgstr "Arquivo"
36 
37 #: files/models.py:23
38 msgid "Type file"
39 msgstr "Tipo de arquivo"
40 
41 #: files/models.py:28
42 msgid "Files"
43 msgstr "Arquivos"
44 
45 #: files/templates/files/create_file.html:10
46 msgid "Add File"
47 msgstr "Adicionar arquivo"
48 
49 #: files/templates/files/create_file.html:38
50 #: files/templates/files/update_file.html:40
51 msgid "Choose your file..."
52 msgstr "Escolha seu arquivo..."
53 
54 #: files/templates/files/create_file.html:68
55 #: files/templates/files/update_file.html:73
56 msgid "The file size shouldnt exceed 10MB"
57 msgstr "O tamanho máximo não pode exceder 10MB"
58 
59 #: files/templates/files/create_file.html:74
60 #: files/templates/files/delete_file.html:34
61 #: files/templates/files/update_file.html:79
62 msgid "Close"
63 msgstr "Fechar"
64 
65 #: files/templates/files/create_file.html:75
66 #: files/templates/files/update_file.html:80
67 msgid "Submit"
68 msgstr "Enviar"
69 
70 #: files/templates/files/delete_file.html:12
71 msgid "Delete File"
72 msgstr "Deletar arquivo"
73 
74 #: files/templates/files/delete_file.html:30
75 msgid "Are you sure to delete "
76 msgstr "Tem certeza que deseja deletar "
77 
78 #: files/templates/files/delete_file.html:35
79 msgid "Delete"
80 msgstr "Deletar"
81 
82 #: files/templates/files/update_file.html:12
83 msgid "Edit File"
84 msgstr "Editar arquivo"
85 
86 #: files/templates/files/update_file.html:48
87 msgid "See current file"
88 msgstr "Visualizar arquivo atual"
```