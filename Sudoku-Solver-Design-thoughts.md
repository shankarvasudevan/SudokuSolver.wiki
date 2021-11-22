The purpose of Sudoku Solver is not necessarily to write a Sudoku solver but to experiment with a bunch of technologies and get familiar with them. The order that I would like to approach it is as follows:

* Build a basic TCP server
* Build a TCP Client in C# that can send Sudoku requests
* Implement the server logic to solve the Sudoku and respond to requests
* Build out a UI for the client using .NET MaUI
* Run the server in a docker container
* Run the client in a docker container
* Profile performance of the server (how long does it spend responding to TCP packets, doing serialisation, logic, etc?)
* Profile performance of the UI 


If I can do those things, I will learn a lot of things and I should document and blog about these
