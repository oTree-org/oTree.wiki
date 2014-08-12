In some experiments, it is necessary for the experimenter to participate actively in the session, either by controlling when participants see particular pages, or by inputting data. You can define experiment pages in essentially the same way as participant pages.

Another use for experimenter pages is to execute code that loops through all participants in the match. For example, you may need some calculation to be done only once after all participants have completed some action. It is awkward to put this code in a participant page, because it may be hard to ensure that the code will be run once and that it will only be run after everyone is done. Using `show_skip_wait`, you can make the experimenter page wait until all participants have completed their action, and similarly, and make the next participant pages wait until the experimenter page has completed its action.

    [Example should go here]

Note that in experimenter forms and views, you can access `self.subsession`, but not `self.participant`, `self.match` and `self.treatment`. This is because from those vary from participant to participant. From the experimenter's perspective, there are multiple participants, matches, and treatments. You can access `self.subsession.participants()`, `self.subsession.matches()`, and `self.subsession.treatments()`, and you can loop through and modify those objects, but afterward you need to call the `.save()` method on each participant/match/treatment object you modify. (This is due to a technical constraint and will not be necessary in a future version of pTree.)

Below are some other things to note.

## forms.py

Experimenter form classes should inherit from `ExperimenterMixin` and `ptree.forms.ExperimenterForm`. Experimenter forms should modify properties of the subsession (for the same reason as stated above about participant, match, and treatment not being defined from the experimenter's point of view):

    class Meta:
        model = models.Subsession
        ...

## views.py

Experimenter view classes should inherit from `ExperimenterMixin` and `ptree.views.ExperimenterPage`.

The experimenter's sequence of pages is defined by a function in views.py called `experimenter_pages()`, which returns a list of pages, the same way the ordinary `pages` function works.
