## russian-checkers.js

The russian-checkers.js file defines the following:

1. design.checkVersion (options modifying the game)
2. design.addDirection (directions on the board)
3. design.addPlayer (players and direction conversion rules)
4. design.addTurn (turn order - not used in this game, because it corresponds to the order in which the players are defined)
5. design.addPosition (positions on the board and offsets for directions between them)
6. design.addZone (special areas on the board)
7. design.addCommand (description of moves of pieces by commands of the stack machine - this part is obsolete)
8. design.addPriority (priority on the mode of moves - captures in checkers are priority)
9. design.addPiece (pieces and their cost)
10. design.addMove (possible movement of pieces)
11. design.setup (initial arrangement of pieces)
12. view.defBoard, view.defPiece (graphic resources used)
13. view.defPosition (screen coordinates of positions)

All this is used to customize the game in the zrf-model.

## common-scripts

I will briefly list what modules are for:

1. underscore (a library that I use often)
2. dagaz.js (creates a global name Dagaz that is used to communicate between modules)
3. zrf-model (universal game model)
4. zobrist.js (Zobrist hashing)
5. common-setup-v2.js (saving and reproducing the arrangement of pieces)
6. 2d-view-v2.js (universal view)
7. move-list-v1.js (converts a sequence of clicks into composite moves)
8. session-manager.js (undo and redo)
9. sound-manager-v2.js (sound effects)
10. random-ai.js, uct-ai-v4.js, forced-ai.js, sgf-parser.js, russian.js, sgf-ai-v2.js, russian-checkers-extension.js (AI)
11. deferred-captures.js (pieces are removed from the board only at the end of the move)
12. russian-captures.js (small bugfix)
13. russian-checkers.js (game configuration)
14. app-v2.js (universal controller)

I think this will be enough to start diving into Dagaz. Pay attention to the  deferred-captures module.
This is where all pieces capturing are carried over to the last phase.

## move description

The description of the move to Dagaz is an array of actions of the following structure:

0 - an array (usually of one element) of positions from which the movement begins (null for drop-moves like Go)
1 - an array (usually of one element) on which the move ends (null for captures)
2 - an array of pieces to be promoted (always not null)
3 - move execution phase