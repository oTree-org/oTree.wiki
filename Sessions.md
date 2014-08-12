In pTree, the term "session" refers to an event where a group of people spend time taking part in pTree experiments.

An example of a session would be: 

> On Tuesday at 3PM, 30 people will come to the lab for 1 hour, during which time they will play a trust game, followed by 2 ultimatum games, followed by a questionnaire. Participants get paid EUR 10.00 for showing up, plus bonus amounts for participating.

A session can be broken down into what pTree calls "subsessions". These are interchangeable units or modules that come one after another. Each subsession has a sequence of one or more pages the participant must interact with. The session in the above example had 4 subsessions:

* Trust game
* Ultimatum game 1
* Ultimatum game 2
* Questionnaire

Each subsession is created by an pTree app. The above session would require 3 distinct apps to be coded:

* Trust game
* Ultimatum game
* Questionnaire

You can define your session's properties in `_ptree_experiments/session.py`. Here are the parameters for the above example:

    SessionType(
        name='My_Session',
        base_pay=1000,
        num_participants=30,
        subsession_apps=['trust', 'ultimatum', 'ultimatum', 'questionnaire'],
        enable_demo=True,
    )        

## Subsession participants vs. session participants

Each session has a number of participants. They are referred to as "session participants". A session participant object in the database stores properties such as the participant's name, how much they made in the session, and what their progress is in the session.

Each subsession has its own "participant" objects in the database that are independent of the other subsessions. Each "subsession participant" (or just "participant" for short) has an attribute called session_participant that refers to the global session participant. In the above example, here is how this participant would be modeled in pTree:

* session participant
    * label: "John Smith"
    * time_started: "3 PM"
    * participants:
        * participant in trust subsession
            * bonus: $0.50
        * participant in ultimatum subsession 1
            * bonus: $0.65
        * participant in ultimatum subsession 2
            * bonus: $0.80
        * participant in questionnaire subsession
            * bonus: $0.00
    * total bonuses for session participant: ($0.50 + $0.65 + $0.80 + $0.00) = $1.95