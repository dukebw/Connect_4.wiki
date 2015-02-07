At the moment a simple Connect 4 grid is displayed and has the functionality of dropping red or blue tokens into the columns. There is a underlying board module that saves the state of the board and provides access.

Current modules:
- board
- graphics
- sdl2_connect4 (main)

Dependencies (Uses):
- board: none
- graphics: board, SDL, SLD_image, string 
- sdl2_connect4: graphics, board