Welcome to the sealed-move wiki!

# Background

Playing games like chess for leisure can be difficult to organise as games can take a long time to finish. Playing remotely, by email for example, is OK but lacks some of the pressure of playing live. Anyone used to playing with a chess clock will understand.

So this application is there to fill the gap. When your opponent has made a move, it remains sealed or unseen until you have the time to look at it and make a responding move. A pre-agreed time limit can be placed on your response so that you must complete the move by a time limit. They will be notified when you have completed the move but won't see the move until they are ready to sit down; and so on.

Not sure if this exists out there anywhere, but 5 minutes googling turned up nothing - I think that's about the modern standard of research these days.

# Ideas

Ultimately this will not be limited to chess, but that's a good starting point. Technically no validation is required on the moves at all, but that might mean that you can't visualise the game on screen.

I'm torn between forcing users to register or just provide codes for games (ids with passwords). You can't send notifications without having emails, but I don't really want to be responsible for storing email addresses in a database online. A compromise might be to investigate using a Twitter or Facebook style login in where the game does not require too much identification details. This could still be a target for attacks, however.

Another reason to allow logins would be so that users can keep track of their history, stats etc. Perhaps even start a ratings and find new matches etc. 

Should games be public or private and password locked. Certainly making moves must be protected, but there may be a way to price privacy down the line.

# Plan

## The Basics
1. Making a new game with a password, sending an email to the opponent but not storing it. Also set up the default timer (overall for the game or per move), and who will go first (allow this to be randomly generated.
2. Allow login to check the game status, see previous moves
3. Accept a move from a player - turns off their timer
4. Allow a player to see the opponents move, which turns the on
5. Some feedback on the screen about the timer
6. Cause the game to go into a certain state if a timer runs out. There may be mitigating circumstances (e.g. power failure) and the other player may allow an extension - don't want to ruin a game in progress
7. Provide an optional field for the email address to notify the other person - remember no emails being stored or logged by the app.

All the above doesn't really need any chess validation. Actually it could work for any type of game given some limit on the number of characters in the move. There are some non-functional things to account for:

1. Must avoid sql injection attacks in the free text form

## Further development
1. Proper graphical user interface to make moves and see the board
2. Review previous moves - play back
3. Text/twitter/facebook notifications
