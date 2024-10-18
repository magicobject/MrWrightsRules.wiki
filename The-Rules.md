1. [[There are no short-cuts so do the job properly]] (Rule 1)
1. [[All code is first class code, including test code, so make it easy for other people to read and understand]] (Rule 2)
1. Code for other people not just for solutions. Choose good file, class, method, and function names
1. Security is your responsibility
1. Prefer functional programming but use OO
1. Prefer immutability – structures that don’t mutate are easier to reason about
1. Pay particular attention to documenting functional solutions, they can be difficult to read if you are new to functional programming
1. Document complex regular expressions – they are often difficult to understand
1. Use docblocks everywhere (intentional programming). Explain the purpose and context of the source file and the purpose of each class/method along with parameters, return types, exceptions etc. If you don't do this your source files are just a stream of your consciousness. Other developers can't read your mind.
1. Log everything – but choose the most appropriate level (if in doubt log) including timing information for API and IO calls
1. When you think you are finished, and all tests pass then refactor for readability
1. Review your own PRs before asking for feedback
1. Document APIs using OpenAPI/similar
1. Document significant pieces of work (Epic level)
1. Avoid TODOs but if they are needed TODOs must be accompanied by a Jira/ADO reference so we capture the technical debt in Jira/ADO
1. Make sure code is lint-clean (i.e. run ESLint)
1. Apply the Scout principle: "Always leave the code base in a better state than you found it."