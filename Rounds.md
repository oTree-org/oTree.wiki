To create a session with multiple rounds of the same game, just repeat the app's name in `session.py`. For example, to have 4 rounds of prisoner's dilemma, you would write this:

    subsession_apps = ['lab_intro', 'prisoner', 'prisoner', 'prisoner', 'prisoner', 'lab_results']

### Round numbers

Subsession objects have an attribute `round_number` that returns the current round number, starting from 1. In the example above, the `round_number` attributes of the prisoner subsessions would be 1, 2, 3, and 4.

### Matching and randomization

For the first round, the participants are randomly matched with one another, and treatments are randomly chosen. By default, the treatments and matches chosen are kept the same for subsequent round. If you would like to change this, you can define either of the following methods in `models.py` on the `Subsession` model:

### def pick_match_groups(self, previous_round_match_groups)

This method defines how participants should be grouped into matches with one another, e.g. partner matching, stranger matching, perfect stranger, etc. 

It should return a list of lists, where each sub-list defines the participants in a match. For example, if you have a game with 2 participants per match, and 6 participants total (meaning 3 matches), this method would return something like:

`[[<P5>,<P4>], [<P2>,<P3>], [<P6>,<P1>] ]`

Looking at the first sub-list above, this means participants 5 and 4 would play together this round, and their `index_among_participants_in_match` attributes would be 1 and 2, respectively. (So within the match, participant 5 would be "player 1".)

The way you should write this method is not to explicitly assign participants by number, but rather to define an algorithm to modify the input argument `previous_round_match_groups`, which is the list containing the matchings from the previous round. For example, if you want participants to be reassigned to the same matches, you should just return the input argument as is, i.e.:

    def pick_match_groups(self, previous_round_match_groups):
        return previous_round_match_groups

If you want participants to be reassigned to the same groups but to have roles randomly shuffled around within their groups (e.g. so player 1 will either become player 2 or remain player 1), you would do this:

    def pick_match_groups(self, previous_round_match_groups):
        match_groups = previous_round_match_groups
        for group in match_groups:
            random.shuffle(group)
        return match_groups

[TODO: pTree should implement the most common matching algorithms like stranger, perfect stranger, etc.]

### def pick_treatments(self, previous_round_treatments)

This method works in a similar way to pick_match_groups, except it has to do with randomizing matches to treatments. [TODO: finish this]

## Accessing data from previous rounds

If you will need to access data from the current subsession in a future subsession, you should store this data in the session participant object, which persists across subsessions. Specifically, each session participant has a field called `vars`, which is a dictionary that can store any data about the participant. For example, if you ask the participant's name in one subsession and you need to access it later, you would store it like this:

`self.participant.session_participant.vars['first name'] = 'Chris'`

Then in a future round, you would retrieve this value like this:

`self.participant.session_participant.vars['first name']` # returns 'Chris'