As part of this computer science project, we implemented various optimization strategies in C to solve the Flood-It game.
Instructions for compiling and running the program:
The Projet_Floodit.zip file contains the source code files (the .c and .h files), the Makefile, and a single .gp file that contains the Gnuplot script for plotting the curves. After extracting the entire folder, open a terminal and make sure you are in the correct directory.
I) To compile: In the terminal, the make command is sufficient.
II) To execute the Flood-it.o file (after compilation): Simply enter the following command in the terminal: ./Flood-it <dimension> <num_colors> <difficulty_level> <seed> <exercise> <display> <graph>
Replace the elements between < > with the desired integer:
dimension: integer > 0
num_colors: integer > 0
difficulty_level: integer
seed: integer
exercise: integer between 0 and 4 (inclusive):
0: trouve_zone_rec (exo1)
1: sequence_aleatoire_rec (exo1)
2: sequence_aleatoire_rapide (exo2)
3: max_bordure (exo3)
4: max_bordure_zone (exo4)
display: 1 or 0:
1: displays the grid (you can see the initial grid being solved)
0: no display
graph: 1 or 0:
0: the call only runs the exercise function
1: the standard call will not work; this argument exists for a specific command you can use (see section III)
III) To generate all data/curves for all functions in a single command: Simply enter the command make graphes.
Note: This call takes significantly more time than the call with graph = 0, particularly because it runs exercise 1 (which will be explained later in the report). This process can take several long minutes; if so, please be patient. (We apologize for the wait.)
To make your job easier and save you time, we have already gathered the data and graphs, and we have included the most relevant results for analysis within this report. However, we chose to leave this command and the graph argument available as a record of our methodology, and in case you wish to run it yourself.

