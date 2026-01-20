The templates section manages the HTML/Jinja2 templates used for the CV exporter.

Skills Manager is based on Django and uses its Jinja2 implementation to inject dynamic values from the selected profile into the template upon rendering it.

Designing the templates is beyond the scope of this documentation, but please refer to the [official Django template designer documentation](https://docs.djangoproject.com/en/5.2/ref/templates/language/) for more details.

To generate the PDF, [Weasyprint](https://weasyprint.org/) is used. As Weasyprint does not emulate a real browser, support for some HTML or CSS features might be missing. Additionally, only one template file is supported. If you need to load CSS or images, you need to host them your own. We recommend using inline style sheets and SVG images to be able to have one, self contained template file.

For each template, you specify its name and an optional description and the template code in raw HTML.

When rendering the result, the following context is supplied to the template (the referenced models are available through the links):

* profile: The [profile data](https://github.com/devobagmbh/skillsmanager/blob/main/skillsManager/models.py#L8)
* profile_meta: The [profile metadata](https://github.com/devobagmbh/skillsmanager/blob/main/skillsManager/models.py#L29)
* languages: The profile's [languages](https://github.com/devobagmbh/skillsmanager/blob/main/skillsManager/models.py#L65)
* educations: The profile's [educations](https://github.com/devobagmbh/skillsmanager/blob/main/skillsManager/models.py#L53)
* certificates: The profile's [certificates](https://github.com/devobagmbh/skillsmanager/blob/main/skillsManager/models.py#L234)
* project_works: Data about the different projects the profile has worked on, ordered by the timeframe starting with the most current one. Each entry has the following keys:
  * project_work: The [project work data](https://github.com/devobagmbh/skillsmanager/blob/main/skillsManager/models.py#L160)
  * skills: The [skills used for that project work](https://github.com/devobagmbh/skillsmanager/blob/main/skillsManager/models.py#L177)
* skills: The assigned [skills of the profile](https://github.com/devobagmbh/skillsmanager/blob/main/skillsManager/models.py#L93), ordered by maturity level descending

## Markdown

Markdown support is available provided by [django-markdown-deux](https://pypi.org/project/django-markdown-deux/) by including

    {% load markdown_deux_tags %}

at the top of the template and then using the markdownify pipe to render a text as html:

    {% remarks|markdown %}