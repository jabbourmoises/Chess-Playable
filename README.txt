Chess Project Overview
This project is a Python-based Chess engine featuring a Graphical User Interface (GUI) and multiple AI players ranging from random and greedy logic to advanced search algorithms using alpha-beta pruning and negamax.

The core game logic and board representation rules are managed by model.py. Individual engine variants like random_ai.py, greedy.py, ab.py, hard_ai.py, and harder_ai.py evaluate board states and make decisions based on the current player token. The main entry point to view and interact with the game is chess_gui.py, which wraps the components into a playable window application.

Project Dependencies
To run the application successfully, your environment needs Python 3.x along with two specific external packages noted in the source scripts. The required external libraries can be installed using the pip package manager by executing the following commands in your terminal:

pip install webcolors
pip install pillow

The project also imports pygame for audio features, which can be installed via pip install pygame if sounds are utilized by the mixer. Other libraries utilized throughout the files—such as tkinter, sys, subprocess, ast, random, time, multiprocessing, and threading—are part of the standard Python library and do not require separate installation.

How to Run the Project
Before launching the game, ensure that all the Python files (such as chess_gui.py, model.py, and the various AI scripts) reside in the exact same directory. You will also need the title image files title_pic_w.png and title_pic.png present in that folder to prevent interface errors when the canvas loads.

To start the game, open your command prompt or terminal, navigate to the project directory, and launch the GUI module with this command:

python "chess_gui(RUNABLE).py"

