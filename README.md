# JavaScript Exercises

These JavaScript exercises are intended to complement the JavaScript content on [The Odin Project](https://www.theodinproject.com/) (TOP). They should only be done when instructed during the course of the curriculum.

> [!IMPORTANT]
> We encourage you to practice your git skills by committing your changes and pushing them to your own fork.  However, please **DO NOT** open a Pull Request to have your solutions merged into this repo or to show your solution.  If we were to merge your changes the exercises would no longer be available as intended for new learners, and opening a PR only causes additional work for us, as we have to close it without merging.

## Contributing

If you have a suggestion to improve an exercise, an idea for a new exercise, or notice an issue with an exercise, please feel free to open an issue after thoroughly reading our [contributing guide](https://github.com/TheOdinProject/javascript-exercises/blob/main/CONTRIBUTING.md).

## How To Use These Exercises

1. Fork and clone this repository. To learn how to fork a repository, see the GitHub documentation on [how to fork a repo](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#forking-a-repository).
   - Copies of repositories on your machine are called clones. If you need help cloning to your local environment you can learn how from the GitHub documentation on [cloning a repository](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository-from-github/cloning-a-repository).
1. **npm installation:** You should have installed npm already in our [Installing Node.js](https://www.theodinproject.com/paths/foundations/courses/foundations/lessons/installing-node-js) lesson. Just in case you need to check, type `npm --version` in your terminal. If you get back `Command 'npm' not found, but can be installed with:`, **do not follow the instructions in the terminal** to install with `apt-get` as this causes permission issues. Instead, **go back to the installation lesson** and install Node with NVM by following the instructions there.
1. **Jest installation:** After cloning this repository to your local machine and installing npm, go **into** the newly created directory (`cd javascript-exercises`) and run `npm install`. This will install Jest and set up the testing platform based on our preconfigured settings. (Note: if you get warnings that packages are out of date or contain vulnerabilities, you can safely ignore them for these exercises.)
1. Each exercise includes the following:
   - A markdown file with a description of the task, an empty (or mostly empty) JavaScript file, and a set of tests.
   - A `solutions` directory that contains an example solution and the same test file with all of the tests unskipped.

   To complete an exercise, you will need to go to the exercise directory with `cd <path to file>` in the terminal and run `npm test exerciseName.spec.js`. For example, to go to the first Foundations exercise "helloWorld", you need to `cd foundations/data_types_and_conditionals/01_helloWorld` then run `npm test helloWorld.spec.js`. This should run the test file and show you the output. When you run a test for the first time, it will fail. This is by design! You must open the exercise file and write the code needed to get the test to pass.
1. Some of the exercises have test conditions defined in their spec file as `test.skip` instead of `test`. This is intentional. Once all `test` cases pass, you will change the next `test.skip` to `test` and test your code again. You will do this until all conditions are satisfied. **All tests must pass at the same time**, and you should not have any instances of `test.skip` in the spec file when you are finished with an exercise.
1. Once you successfully finish an exercise, check the `solutions` directory within each exercise.
   - You should not be checking the solution for an exercise until you finish it!
   - If your solution differs from TOP's solution (and still passes the exercise's requirements), that is completely fine. The provided solution is only an example and there are always multiple approaches. Feel free to ask in our Discord if there are parts of the example solution you do not understand.

> [!IMPORTANT]
> Do not submit your solutions to this repo, as any PRs that do so will be closed without merging.

The first exercise, `helloWorld`, will walk you through the process in-depth.

## Debugging

To debug functions, you can run the tests in the Visual Studio Code debugger terminal. You can open this by clicking the "Run and Debug" icon on the left or pressing <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>D</kbd>, then clicking JavaScript Debug Terminal. You will be able to set breakpoints as you would in the Chrome DevTools debugger. You can run `npm test exerciseName.spec.js` to then execute your code up until your breakpoint and step through your code as necessary. **NOTE**: To take advantage of the debugger, you **MUST** run the script in the debugger terminal, not the bash or zsh terminal.

## My Progress: Data Types and Conditionals (01-05)
```

> javascript-exercises@1.0.0 test
> jest data_types_and_conditionals/0[1-5] --testPathIgnorePatterns=solutions --verbose --colors=false

PASS foundations/data_types_and_conditionals/05_joinStrings/solution/joinStrings-solution.spec.js
  follow
    ✓ firstName is Carlos (15 ms)
    ✓ lastName is Stevenson (2 ms)
    ✓ thisYear is 1965 (1 ms)
    ✓ birthYear is 1947
    ✓ greeting is properly output (1 ms)
    ✓ fullName is Carlos Stevenson (4 ms)
    ✓ age is 18 (1 ms)

  console.log
    Hello! My name is Carlos Stevenson and I am 18 years old.

      at Object.log (foundations/data_types_and_conditionals/05_joinStrings/joinStrings-example.js:8:9)

PASS foundations/data_types_and_conditionals/05_joinStrings/joinStrings-example.spec.js
  joinStrings-example
    ✓ birthYear is 1947 (1 ms)
    ✓ thisYear is 1965 (1 ms)
    ✓ firstName is Carlos
    ✓ lastName is Stevenson
    ✓ greeting is put together correctly (1 ms)

PASS foundations/data_types_and_conditionals/03_numberChecker/solution/numberChecker-solution.spec.js
  numberChecker
    ✓ returns true when number is 1000 (2 ms)
    ✓ returns true when number is 10 (1 ms)
    ✓ returns false when number is 9
    ✓ returns false when number is 6

PASS foundations/data_types_and_conditionals/04_mathEquations/solution/mathEquations-solution.spec.js
  math
    ✓ a is 0 (2 ms)
    ✓ b is 9
    ✓ c is 66
    ✓ d is 1
    ✓ e is -8 (1 ms)
    ✓ f is 68 (1 ms)

PASS foundations/data_types_and_conditionals/01_helloWorld/solution/helloWorld-solution.spec.js
  Hello World
    ✓ says "Hello, World!" (2 ms)

PASS foundations/data_types_and_conditionals/02_addNumbers/solution/addNumbers-solution.spec.js
  addNumbers
    ✓ adds the numbers together (1 ms)

PASS foundations/data_types_and_conditionals/05_joinStrings/joinStrings.spec.js
  step 2
    ✓ firstName is Carlos (2 ms)
    ✓ lastName is Stevenson (1 ms)
    ✓ thisYear is 1965
    ✓ birthYear is 1947
    ✓ greeting is properly output (1 ms)
  step 3
    ✓ fullName is Carlos Stevenson (1 ms)
    ✓ age is 18

PASS foundations/data_types_and_conditionals/01_helloWorld/helloWorld.spec.js
  Hello World
    ✓ says "Hello, World!" (1 ms)

PASS foundations/data_types_and_conditionals/04_mathEquations/mathEquations.spec.js
  math
    ✓ a is 0 (1 ms)
    ✓ b is 9 (1 ms)
    ✓ c is 66
    ✓ d is 1
    ✓ e is -8 (1 ms)
    ✓ f is 68

PASS foundations/data_types_and_conditionals/02_addNumbers/addNumbers.spec.js
  addNumbers
    ✓ adds the numbers together

PASS foundations/data_types_and_conditionals/03_numberChecker/numberChecker.spec.js
  numberChecker
    ✓ returns true when number is 1000 (2 ms)
    ○ skipped returns true when number is 10
    ○ skipped returns false when number is 9
    ○ skipped returns false when number is 6

Test Suites: 11 passed, 11 total
Tests:       3 skipped, 40 passed, 43 total
Snapshots:   0 total
Time:        1.459 s, estimated 2 s
Ran all test suites matching data_types_and_conditionals/0[1-5].
```

**Duration:** Finished exercises 01-05 in about 50 minutes (Dec 13, 2026).
