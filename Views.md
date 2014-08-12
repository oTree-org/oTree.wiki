Each page that your participants see is defined by a `Page` class in `views.py`. (You can think of "views" as a synonym for "pages".)

For example, if your experiment involves showing the participant a sequence of 5 pages, your `views.py` should contain 5 page classes.

At the bottom of your `views.py`, you must have a `pages()` function that specifies the order in which participants are routed through your pages. For example:

    def pages():
        return [Start, Offer, Accept, Results]

This function should list all pages that anybody will see. You can filter individual pages from being seen by specific participants by using the `show_skip_wait` method.

The participant must submit a valid form before they get routed to the next page. If the form they submit is invalid (e.g. missing or incorrect values), it will be re-displayed to them along with the list of errors they need to correct.

Here is what the code of a page should define (along with what attribute/method defines it):

## Page

### participant, match, treatment, subsession
These attributes are provided automatically. For example, inside a method definition, you can access the current participant with `self.participant`, just as you can in `models.py` or `forms.py`.

### template_name

The name of the HTML template to display.

Example:

    # This will look inside your app under the 'templates' directory, 
    # to '/app_name/MyView.html'
    template_name = 'app_name/MyView.html'
    
### def get_form_class(self)

The form to display on this page. Usually, this will be the name of a form class defined in your `forms.py`.
(See the forms page for more info.)

Example:

    def get_form_class(self):
        return app_name.MyForm

### def variables_for_template(self)

Get any variables that will be passed to the HTML template. Add them to the dictionary as key-value pairs.

Example:

    def variables_for_template(self):
        return {'max_amount_offered': currency(self.treatment.max_amount_offered),
                'reject_payoff': currency(self.treatment.payoff_if_rejected)}

Note that this method will be re-executed each time the participant refreshes the page reloads the page (or submits an invalid form, which triggers a page reload). Make sure this doesn't cause undesired behavior. For example, if your code generates a payoff for the participant based on a random number generator, the participant could exploit this by refreshing the page until they get the payoff they want. To prevent issues like this, you can check if this variable has already been set, like this:

    if self.participant.payoff is None:
        self.participant.payoff = randint(0,100)

### def participate_condition(self)

Should return True if the page should be shown, and False if the page should be skipped. Default behavior is to show the page.

For example, if you only want a page to be shown to P2 in each match:

    def participate_condition(self):
        return self.participant.index_among_participants_in_match == 2
    
### def after_valid_form_submission(self)

After the participant submits the form, pTree makes sure that it has all the required values (and re-displays to the participant with errors otherwise).

Here you can put anything additional that should happen after the form validates. If you don't need anything to be done, it's OK to leave this method blank, or to leave it out entirely.

## def variables_for_all_templates(self)

This function is useful when you need certain variables to be passed to multiple pages in your app.
Instead of repeating the same values in each `variables_for_template`, you can define it in this function at the top of your views.py.

<!---
### time_limit_in_seconds()

Your page can have a time limit, in which case the participant will see a countdown timer on the page.
This method lets you define what that time limit is.
If the user exceeds the time limit, they can still submit the form, but once they submit,
the `time_limit_was_exceeded` attribute will be set to `True`, which you can use to do anything you want.
--->

## Wait pages

If you have a wait page in your sequence of pages, then pTree waits until all participants have arrived at that point in the sequence, and then all participants are allowed to proceed. `MatchWaitPage` waits for all participants in the match group, whereas `SubsessionWaitPage` waits for all participants in the subsession.

Wait pages can define the following methods:

### def action(self)

A wait page can also define an `action` method that contains code to be executed once all participants have arrived at the wait page. For example, this method can determine the winner of an auction and set each participant's payoff.

### def title_text(self)

The text in the title of the wait page.

### def body_text(self)

The text in the body of the wait page.

## Currency formatting
You can use the `currency()` function to convert integer amounts to formatted currency strings. For example, `currency(80)` returns `"$0.80"`. pTree defaults to USD, but you can set to any currency code by specifying `CURRENCY_CODE` in your project's `settings.py`. For example, you can set it to "EUR", "GBP", and so on.