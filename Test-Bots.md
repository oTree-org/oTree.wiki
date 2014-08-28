Automated tests are an essential part of building a oTree app. You can easily program a bot that simulates multiple players simultaneously playing your app.

Tests with dozens of bots complete with in seconds, and afterward automated tests can be run to verify correctness of the app (e.g. to ensure that payoffs are being calculated correctly).

This automated test system saves the programmer the time and frustration of having to re-test the application every time something is changed.

### Launching tests
Let's say you want to test the session named "Ultimatum Game" in `session.py`. To test, run the following command from your project's root directory:

    python manage.py test "Ultimatum game"

Note that rather than entering the name of the app, you enter the name of your session, as specified by the argument you pass to `session.py`'s `create` function. You can also omit this argument to test the default session: `python manage.py test`.

This command will test the session, with the number of participants specified in `session.py`. For example, if `session.py` has `num_players` set to 30, that means when you run the tests, 30 bots will be instantiated and will play concurrently.

To run tests for all sessions in `session.py`, run:

    python manage.py test_all

### Writing tests

Tests are contained in your app's `tests.py`. Fill out the `play()` method of your `PlayerBot` (and `ExperimenterBot` if you have experimenter pages. It should simulate each page submission. For example:

    self.submit(views.Start)
    self.submit(views.Offer, {'offer_amount': 50})

Here, we first submit the `Start` page, which does not contain a form. The next page is `Offer`, which contains a form whose field is called `offer_amount`, which we set to `50`. This is a way of automating the task of 

Your test bot must simulate playing the game correctly. The bot in the above example would raise an error if the page after `Start` was called `Instructions` rather than `Offer`, or if the field `offer_amount` was actually called something else. Your test bot is a specification of how you expect your app to work, so when it raises an error, it will alert you that your app is not behaving as intended.

Rather than programming many separate bots, you program one bot that can play any variation of the game. For example, if you have different treatment groups that play different pages, you can branch by checking a variable on the treatment. For example, here is how you would play if one treatment group sees a "threshold" page but the other treatment group should see an "accept" page:

        if self.treatment.threshold:
            self.submit(views.Threshold, {'offer_accept_threshold': 30})
        else:
            self.submit(views.Accept, {'offer_accepted': True})

If player 1 in a match sees different pages from player 2, you can define separate methods `play_p1()` and `play_p2()` and branch like this:

        if self.player.index_among_players_in_match == 0:
            self.play_p1()
        else:
            self.play_p2()

To get the maximal benefit, your bot should thoroughly test all parts of your code. Here are some ways you can test your app:

* Ensure that it correctly rejects invalid input. For example, if you ask the user to enter a number between 1 and 10, you can verify that entering 11 will be rejected by using the `submit_with_invalid_input` method as follows. This line of code will raise an error if the submission is _accepted_:

    `self.submit_with_invalid_input(views.EnterNumber, {'my_number': 11})`

* You can put assert statements in your code to check that the correct values are being stored in the database. For example, if a player's bonus is defined to be 100 minus their offer, you can check your program is calculating it correctly as follows:

    `self.submit(views.Offer, {'offer': 30})`

    `assert self.player.bonus == 70`

* You can use random amounts to test that your program can handle any type of random input:

    `self.submit(views.Offer, {'offer': random.randint(0,100)})`


Bots can either be programmed to simulate playing the game according to an ordinary strategy, or to test "boundary conditions" (e.g. by entering invalid input to see if the application correctly rejects it). Or yet the bot can enter random input on each page. 

If your app has [[Experimenter Pages]], you can also implement the `play` method on the `ExperimenterBot`.

