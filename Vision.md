## Free and Open
Traffloat is a FOSS.
All standards, including file format and protocol, are to be open to everyone.
Never try to perform any tricks that prevent users from modifying
the source code and save files or creating custom clients.

This also means that Traffloat should not trust the integrity of any clients.
Data received from peer clients must always be validated,
because modified clients are allowed and expected.
Servers should verify that clients are not sending data that give unfair advantage.

## Customizable
Traffloat is created to *entertain* players, not to *control* players.
Players shall have the freedom to control how their exact game behaviour.

Reified game logic should be defined in client Game Definition files, not in the code itself.
Avoid hardcoding logic into the game where possible.
While core game *mechanisms* like liquid flow, inhabitant action models, etc. must be implemented in code,
the tuning of the exact behaviour and how they are presented in the game
should remain configured in the Game Definition.
In another sense, Traffloat is more like a game engine running a game defined by the Game Definition file.

## Simplistic
Not everyone has a fast network or powerful CPU/GPU.
Do not bundle unnecessary resources to the game.
Not everyone finds it exciting to spend half an hour downloading a gigabytes-large resource bundle.
While better graphics are always good to have,
more lightweight and portable alternatives should always be provided.

## Rigorous
The codebase strives to be as rigorous as possible in the long term.
Always prefer approaches that enable more compile-time validation.