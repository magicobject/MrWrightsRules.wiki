---
noteId: "3a790030909511ef80c23f22dd35b0d4"
tags: []

---

# Rule 2

## All code is first-class code, so make it easy for other people to read

What is code for? If you think its just to solve a problem you may have missed something.

There is a problem in the name "code". If what developers do is "coded" is some sense i.e. not immediately obvious to the reader then there is significant danger that anyone reading the code will misunderstand it, and that includes the author of the code him/herself.

**Code exists primarily to convey a technical solution to other people's minds**. If it fails to do that then it is poor and potentially dangerous code.

The main implications of this are:

1. The application code and the test code work together, so it must be just as easy to understand the application code as the test code. That means that you should apply professional best practice to ALL code.
1. Use all means possible to clearly convey what you are trying to do to the reader.

## All code is first class code. Test Code is Code => Test Code is first class code
Your test code should always be of the same quality as any other code. It should be easy to understand with good naming that describes the behaviour of the system under test.

* Code tends to be write-optimised - but it *should* be read-optimised.
