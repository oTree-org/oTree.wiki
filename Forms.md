_FIXME: forms.py has been removed; update this page to reflect this._

Most of your app's Views will display a form to the player.

Your forms are defined in ``forms.py`` in your app. [[Views]] explains how to include these forms in your pages.

Each Form class must contain inside it a `Meta` class:

    class Meta:
        model = models.Player
        fields = ['amount_offered',
                  'comment']
  
* `model` refers to the model that this form modifies. It will most commonly be `models.Player` or `models.Match`.
* `fields` is a list of the field names from the model specified in `model` to include in the form.

Your forms can also define the following methods:

#### `def choices(self)`

Lets you specify choices for a dropdown field. Return a dictionary in the same format as `initial_values`. You can also set choices for a field in `models.py` using the `choices` argument, specifying choices here allows you to make the choices dynamic, i.e. they can depend on the current player/match/treatment/etc.

#### `def labels(self)`

Specify the labels of the fields. Return a dictionary in the same format as `initial_values`.

Example:

    def labels(self):
        return {'amount_returned': 
                """If given {} (which gets multiplied into {}),
                   I want to send back:""".format(self.match.amount_offered,
                                                  self.match.amount_after_multiplying())}

#### `def order(self)`

Return a list that specifies the order in which the fields are displayed. You can also intersperse content like subheadings and explanatory text between your form fields by using `HTML` objects as shown in this example:

    def order(self):
        return [
            'field_a',
            'field_b',
            HTML('<h3>The below field is Field C<h3>'),
            'field_c',
        ]

#### `def {field_name}_error_message(self, value)`

oTree automatically validates all input submitted by the user. For example, if you have a form containing a `PositiveIntegerField`, oTree will not let the user submit values that are not positive integers, like `-1`, `1.5`, or `hello`.

Additionally, You can define a method called `[your field name]_error_message` that does additional validation of any form field.

For example, let's say your form has a field called `amount_returned`, which cannot be greater than the match's `amount_offered`. You would enforce this as follows:

    def amount_returned_error_message(self, value):
        if value > self.match.amount_offered:
            return 'Amount returned cannot be greater than amount offered'

#### `def initial_values(self)`

Allows you to pre-fill form fields with initial/default values. Return a dictionary where the keys are field names and the values are the inital values of those fields in the form.

Example

    def initial_values(self):
        return {'my_field': self.treatment.initial_amount}

    
#### `def __init__(self, *args, **kwargs)`

The list `fields` (within the Meta class, see top of page) defines the field names that are included in the form. This list is static. However, if you want to dynamically customize this list, e.g. remove a choice depending on previous player or experimenter input, you can do so using the `__init__` method.

For example:

    def __init__(self, *args, **kwargs):
        super(MyForm, self).__init__(*args, **kwargs)  # inherit from MyForm; we only want to make a change

        num = self.treatment.remove_which_field()            # suppose num = 4
        del self.fields['my_field_{}'.format(field_number)]  # then my_field_4 is not displayed in the form