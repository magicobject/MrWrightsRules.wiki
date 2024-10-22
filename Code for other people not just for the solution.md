# Rule 3

## Code for other people not just for the solution

Mode code is write optimised. The author just wanted to get their story points in the bank, by creating a solution as quickly as possible. They were focusing on the solution. Instead they *should* have been focusing on the reader.

Program with intent

* Good comments are important - you can not express intent purely in the code: some external source of intent is needed
* Be clear about what your code is going to do
* Say what it is going to do up front
* Choose good file, class, method, and function names
* Use docblocks everywhere - the descriptions in docblocks are excellent containers for intent. Many IDEs create docblocks almost for free
* Write unit tests first - these help to document the intent of your application code
* Consider and explain edge effects

If you don't program with intent your source files are just a stream of your consciousness. Other developers can't read your mind.

### More on Docblocks

Explain the purpose and context of the source file and the purpose of each class/method along with parameters, return types, exceptions etc.

### Remember

* Code is read far more frequently than it is written so make it easy to read and understand
