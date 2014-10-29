## Guidelines for developers contributing to oTree's library of games

### Keep it simple
The purpose of the oTree sample games library is to show examples so that new users can understand how to do things in oTree. They will then copy-paste these code snippets when they create their own apps. So, we want a consistent coding style in the oTree library, especially because many users will be novice Python programmers. In general we should avoid complex code and algorithms. We should also try to avoid code that relies on less commonly used Python/Django features or "tricks"/hacks. Even if it works nicely in a particular context, these risk causing confusion when someone copies them without really understanding.

Examples of code that could confuse a newcomer:
* Using `a[::-1]` to reverse a list (not obvious what this is doing, and hard to Google
* Decorators like `@property` or `@staticmethod`
* Using class inheritance within your app (e.g. subclassing one view from another, other than subclassing oTree's built-in views)

### Consistency
* Don't delete unused imports in the <standard imports> section; a user should always be able to rely on those being there.

### Don't repeat yourself
* If a certain page is being repeated in multiple apps, it may be better suited as a separate app that gets added to `subsession_apps` for each session in `sessions.py`. Examples: surveys and feedback pages.
* You should obey to Django's "Don't repeat yourself" principle: "Every distinct concept and/or piece of data should live in one, and only one, place. Redundancy is bad."
 * Numeric constants, even simple ones like 0.5 or 3, should go in the `Constants` class



* Field labels should go in the template formrow, rather than the model field's `verbose_name`.
* `null=True` is not necessary in your model field declarations; in oTree these are null by default.

### Separate logic from presentation
* User-facing strings should be defined in the template wherever possible. This is to keep a separation between logic and UI, which makes it easier for a non-programmer to modify a string, since they only have to look at the HTML. Also, in the template, strings are displayed in context, whereas if they are defined in Python code, they are usually out of context.
* Try not to put much logic in templates. It makes it hard for a non-programmer to understand and edit the template, and anyways logic in templates is often more verbose and harder to debug.

## Intro to oTree for Django developers
[todo]

## How to define a model

oTree models are Django models. To be able to define a model, you need to read the Django documentation on models and understand:

* Different types of model fields. The [full list is here](https://docs.djangoproject.com/en/dev/ref/models/fields/#model-field-types). You don't have to know all field types. Just make sure you at least know ``IntegerField``, ``PositiveIntegerField``, ``CharField``, ``BooleanField``, ``NullBooleanField``, and ``DecimalField``. oTree also has a special `MoneyField` type.
* Field options [are here] (https://docs.djangoproject.com/en/dev/topics/db/models/#field-options).
* Verbose field names [explained here] (https://docs.djangoproject.com/en/dev/topics/db/models/#verbose-field-names).
* Model methods [explained here] (https://docs.djangoproject.com/en/dev/topics/db/models/#model-methods).

## oTree models reference

In your ``models.py`` file, you will find pre-generated model classes (Player, Group, Treatment, and Subsession) that inherit from oTree's built-in models (BasePlayer, BaseGroup, BaseTreatment, and BaseSubsession).

The base models already define many fields and methods that will come in handy for you;
they are documented below.

What you need to do in your models is:

* Fill out any required methods
* Define any fields that you would like to be stored in the database (in addition to the ones listed below)
* Define any new methods you want on your models.
