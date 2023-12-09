# CS-3110 Final Project - StockHome
This is a OCaml/Python program that pulls stock data from the yahoo finance API for a user to manipulate or track. Using data from the API, a user can build a portfolio, track stock data, save and write configurations, and more. 
-----------------------------------
![alt text](https://github.coecis.cornell.edu/rw645/StockHome/tree/main/Screenshot.png?raw=true "The Home Page")

## Install 
First, download the source code. 
Then, run `make dependencies`. 
Then, run `make gui`. 

*For more details check `INSTALL.md`*

## Makefile
The Makefile has several commands that can be used, such as:

- `make dependencies` : Downloads all releveant dependencies from the terminal
- `make gui`: Executes gui.ml to create a GUI window running the application
- `make display`: Executes display.ml to create a UI in the terminal for testing and demonstration purposes
- `make lines` : Returns line count of project (run `sudo apt install cloc` first)

And others.

## Project Members 
- Ryan Wu [kreshank](https://github.com/kreshank) 
- Leo Lu ll865@cornell.edu 
- Bodong Liu bl576@cornell.edu 
- Bhuwan Bhattarai bb623@cornell.edu 
