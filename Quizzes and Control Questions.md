Sometimes you will need to ask participants questions for which the correct answer is known.

For example, before they play a game you may want to ask control questions to test how well they understood the instructions, and then tell them which questions they got right or wrong.

In `models.py`, a quiz field is defined in the same way as any other field, but you should add the following arguments: `correct_answer`, which defines the correct answer to the question, and `correct_answer_explanation`, which can be a text description explaining to the participant why the chosen answer is correct.



See the "quiz" app in the library, specifically the extra kwargs to model fields and player.get_quiz_question(field_name).

https://github.com/oTree-org/oTree/blob/master/quiz/models.py