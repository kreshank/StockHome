# CS-3110 Final Project - StockHome
This is a OCaml/Python program that pulls stock data from the Yahoo Finance API for a user to manipulate or track. Using data from the API, a user can build a portfolio, track stock data, save and write configurations, and more. 
-----------------------------------
![Home](https://media.github.coecis.cornell.edu/user/14972/files/88058bc2-be7e-4f33-9430-db5832dd1119)
![Watchlist](https://media.github.coecis.cornell.edu/user/14972/files/642536a8-d06d-4041-8f82-cb532bd99331)
![Trade](https://media.github.coecis.cornell.edu/user/14972/files/4b012a1f-0820-485e-9af7-377378c62076)


## Setup and Dependencies
Requires Python 3.6+, pip3, and Pandas 1.5.3 (yahoo_fin dependencies).
After downloading source code, run `make dependencies` in command line. After everything sucessfully downloads, you can run `make gui` in the command line to run the actual program.

*For more detailed instructions, check `INSTALL.md`.*

## Makefile
The Makefile has several commands that can be used, such as:

- `make dependencies` : Downloads all releveant dependencies from the terminal
- `make gui`: Executes gui.ml to create a GUI window running the application
- `make lines` : Returns line count of project (run `sudo apt install cloc` first)

And others.

## Project Members 
- Ryan Wu [kreshank](https://github.com/kreshank) 
- Leo Lu ll865@cornell.edu 
- Bodong Liu bl576@cornell.edu 
- Bhuwan Bhattarai bb623@cornell.edu 
