To create a session with multiple rounds of the same game, just repeat the app's name in `session.py`. For example, to have 4 rounds of prisoner's dilemma, you would write this:

    subsession_apps = ['lab_intro', 'prisoner', 'prisoner', 'prisoner', 'prisoner', 'lab_results']

### Round numbers

Subsession objects have attributes `round_number` and `number_of_rounds`. `round_number` returns the current round number, starting from 1. In the example above, the `round_number` attributes of the prisoner subsessions would be 1, 2, 3, and 4, and `number_of_rounds` would be 4.


### Matching and randomization

For the first round, the players are randomly matched with one another, and treatments are randomly chosen. By default, the treatments and matches chosen are kept the same for subsequent round. If you would like to change this, you can define either of the following methods in `models.py` on the `Subsession` model:

#### `def pick_match_groups(self, previous_round_match_groups)`

This method defines how players should be grouped into matches with one another, e.g. partner matching, stranger matching, perfect stranger, etc.

It should return a list of lists, where each sub-list defines the players in a match. For example, if you have a game with 2 players per match, and 6 players total (meaning 3 matches), this method would return something like:

`[[<P5>,<P4>], [<P2>,<P3>], [<P6>,<P1>] ]`

Looking at the first sub-list above, this means players 5 and 4 would play together this round, and their `index_among_players_in_match` attributes would be 1 and 2, respectively. (So within the match, player 5 would be "player 1".)

The way you should write this method is not to explicitly assign players by number, but rather to define an algorithm to modify the input argument `previous_round_match_groups`, which is the list containing the matchings from the previous round. For example, if you want players to be reassigned to the same matches, you should just return the input argument as is, i.e.:

    def pick_match_groups(self, previous_round_match_groups):
        return previous_round_match_groups

If you want players to be reassigned to the same groups but to have roles randomly shuffled around within their groups (e.g. so player 1 will either become player 2 or remain player 1), you would do this:

    def pick_match_groups(self, previous_round_match_groups):
        match_groups = previous_round_match_groups
        for group in match_groups:
            random.shuffle(group)
        return match_groups

[TODO: oTree should implement the most common matching algorithms like stranger, perfect stranger, etc.]

#### `def pick_treatments(self, previous_round_treatments)`

This method works in a similar way to pick_match_groups, except it has to do with randomizing matches to treatments. [TODO: finish this]

## Accessing data from previous rounds

Player objects have a method `me_in_previous_rounds()` that returns a list of players representing the same participant in previous rounds of the same app. For example, if you wanted to calculate a participant's payoff for all previous rounds of a game, plus the current one:

        me_in_previous_rounds = self.player.me_in_previous_rounds()
        cumulative_payoff = sum(p.payoff for p in me_in_previous_rounds) + self.player.payoff

Similarly, subsession objects have a method `previous_rounds` that works the same way.

## Accessing data from previous subsessions in different apps

The above method only works if the same app is repeated for multiple rounds. If you want to pass data between subsessions of different app types (e.g. the participant is in the questionnaire and needs to see data from their ultimatum game results), you should store this data in the participant object, which persists across subsessions. Each participant has a field called `vars`, which is a dictionary that can store any data about the player. For example, if you ask the participant's name in one subsession and you need to access it later, you would store it like this:

`self.player.participant.vars['first name'] = 'Chris'`

Then in a future subsession, you would retrieve this value like this:

`self.player.participant.vars['first name']` # returns 'Chris'