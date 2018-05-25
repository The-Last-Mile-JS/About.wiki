![For Students](https://img.shields.io/badge/For-Students-orange.svg)<br>
The students interact with the coding system by:
- [solving questions by pulling the questions and pushing the solutions](#solving-questions)
- [using the downloadable code runner](#coderunner)

## Solving Questions
### First time using the system
The student creates the branch of his name (or receives the branch set up by his instructor which has limited access) and pushes his/her solutions to his remote branch.
```bash
$ git clone username@servername:Desktop/git_server/Problems-Submissions.git
$ cd Problems-Submissions
$ git checkout -b NAME # creating and switching to the personal branch

... # actions of solving a problem

$ git add <file>
$ git commit -m “NAME solves Chapter_Name/Question_Name”
$ git push origin NAME
```

### Using the System for Subsequent Times
The student fetches his branch and merges his branch with `master` branch to update the problems. The early fetching-and-merging workflow is based on the assumption that the admin is not updating the questions on the `master` branch when the students are working on the questions.
```bash
$ git clone username@servername:Desktop/git_server/Problems-Submissions.git
$ cd Problems-Submissions
$ git fetch origin NAME # fetching personal branch that contains previously submitted solutions
$ git checkout NAME # switching to the personal branch
$ git merge master # include new problems pushed by the instructor

... # actions of solving a problem

$ git add <file>
$ git commit -m “NAME solves Chapter_Name/Question_Name”
$ git push origin NAME
```

### Directory of Cloned Repository
Underneath the *Problems* folder, the subfolders are the topics of the questions, and the sub-subfolders contains the questions within the topics along with the code runner.
```
\Problems-submissions
|_____\node_modules
|_____\Problems
       |_____\Basic_Math
              |_____\multiply
                     |_____\code-runner
                            |_____code_runner.js
                            |_____tap.js
                            |_____unit_test.js
                     |_____problem.js
              |_____\subtraction
              |_____...
       |_____\Recursion
       |_____...
```

### Answering the Problems
- Do not remove the first line of the comment of the file.
- Do not remove the `module.export` object, which is necessary for code-checking.
- Follow the instruction in the *problem.js* and answer in the space given.

### Scenarios in Pushing the Solutions
1. When you create the branch for the first time and push your solutions to your remote branch, you will see an error ""

<a name="coderunner"></a>
## Using the Code Runner
### Calling the Given Unit Tests on The Written Code
After writing the codes in the *"problem.js"* file, entering the directory code_runner and calling `node tap.js code_runner.js` on his command line, the student will see the following report in his CLI.<br>
![Output](https://github.com/The-Last-Mile-JS/code-runner-student/blob/master/assets/Output.png)

### Customizing the Unit Tests
The student can go to *"code_runner/unit_test.js"* and modify two fields of `module.exports` object:
1. test cases in the testCases field
2. expected outputs in the answers field