## Intro to oTree for Django developers
[TODO: add content]

## How to define a model

oTree models are Django models. To be able to define a model, you need to read the Django documentation on models and understand:

* Different types of model fields. The [full list is here](https://docs.djangoproject.com/en/dev/ref/models/fields/#model-field-types). You don't have to know all field types. Just make sure you at least know ``IntegerField``, ``PositiveIntegerField``, ``CharField``, ``BooleanField``, ``NullBooleanField``, and ``DecimalField``. oTree also has a special `MoneyField` type.
* Field options [are here] (https://docs.djangoproject.com/en/dev/topics/db/models/#field-options).
* Verbose field names [explained here] (https://docs.djangoproject.com/en/dev/topics/db/models/#verbose-field-names).
* Model methods [explained here] (https://docs.djangoproject.com/en/dev/topics/db/models/#model-methods).

## oTree models reference

In your ``models.py`` file, you will find pre-generated model classes (Player, Match, Treatment, and Subsession) that inherit from oTree's built-in models (BasePlayer, BaseMatch, BaseTreatment, and BaseSubsession).

The base models already define many fields and methods that will come in handy for you;
they are documented below.

What you need to do in your models is:

* Fill out any required methods
* Define any fields that you would like to be stored in the database (in addition to the ones listed below)
* Define any new methods you want on your models.
