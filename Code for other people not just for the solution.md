# Rule 3

## Code for other people not just for the solution

Mode code is write optimised. The author just wanted to get their story points in the bank, by creating a solution as quickly as possible. They were focusing on the solution. Instead they *should* have been focusing on the reader.

### Program with intent

It is perfectly possible to write code that does not do what you intended or does not correctly address an edge case.

* Good comments are important - you can not express intent purely in the code: some external source of intent is needed
* Be clear about what your code is going to do
* Say what it is going to do up front
* Choose good file, class, method, and function names
* Use DocBlocks everywhere - the descriptions in DocBlocks are excellent containers for intent. Many IDEs create DocBlocks almost for free
* Write unit tests first - these help to document the intent of your application code
* Consider and explain edge effects

If you don't program with intent your source files are just a stream of your consciousness. Other developers can't read your mind.

### More on DocBlocks

Use DocBlocks to explain the purpose and context of the source file and the purpose of each class/method along with parameters, return types, exceptions etc.

### More ways to code for other people

1. Prefer functional programming but use OO
1. Prefer immutability – structures that don’t mutate are easier to reason about
1. Pay particular attention to documenting functional solutions, they can be difficult to read if you are new to functional programming
1. Document complex regular expressions – they are often difficult to understand
1. Log everything – but choose the most appropriate level (if in doubt log) including timing information for API and IO calls
1. When you think you are finished, and all tests pass then refactor for readability
1. Review your own PRs before asking for feedback
1. Document APIs using OpenAPI/similar
1. Document significant pieces of work (Epic level)
1. Avoid TODOs but if they are needed TODOs must be accompanied by a Jira/ADO reference so we capture the technical debt in Jira/ADO
1. Make sure code is lint-clean (i.e. run ESLint)
1. Apply the Scout principle: "Always leave the code base in a better state than you found it."

### Remember

* Code is read far more frequently than it is written so make it easy to read and understand
* Give some external frame of reference apart from the executable code to explain your intent - never leave another developer thinking "What did the author(s) really intend"

### Corollory - Avoid Stream of Consciousness Programming

Firstly a warning - some people take this to mean a sort of hypnotic state where after you've been programming for a while you start automatically putting stuff in the right place. Thats absolutely not what I mean here.

Stream of Consciousness Programming is where the developer just pours out their thoughts into the code editor with no prior consideration of intent. The effect for other developers, when reading such code, is rather like being transported into someone else's dream. You will see cleear problems and disconnects in thinking. Boundary conditions will not be handled well. There will be little thought as to failure modes. You will find yourself asking what their intention was. Then things get worse, since you can't figure out their, intention you start asking what was going through their mind. Then things get worse as you realise that there was very little going through their mind. The things get worse as you realise the code is in production and doing something that does not have a strong definition. Any change to the code will make things worse. The only thing to do is to rewrite the code, if only you could figure out what it was intended to do in the first place.

