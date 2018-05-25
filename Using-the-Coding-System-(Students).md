![For Students](https://img.shields.io/badge/For-Students-orange.svg)<br>
The students interact with the coding system by:
- [Solving Questions by Pulling the Questions and Pushing the Solutions](#solving-questions)
- [Using the downloadable code runner](#coderunner)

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
$ git fetch origin NAME # fetching personal branch that contains previously submitted solution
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
       |_____...
