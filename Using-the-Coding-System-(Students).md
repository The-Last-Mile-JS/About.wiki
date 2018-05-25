![For Students](https://img.shields.io/badge/For-Students-orange.svg)<br>
The students interact with the coding system by:
- [Solving Questions by Pulling the Questions and Pushing the Solutions](#solving-questions)
- [Using the downloadable code runner](#coderunner)

## Solving Questions
### First time using the system
The student has to create the branch of his name (or receive the branch set up by his instructor which has limited access) and push his/her solutions to his remote branch.
```bash
$ git clone username@servername:Desktop/git_server/Problems-submissions.git
$ cd Problems-submissions
$ git checkout -b NAME # creating and switching to personal branch

... # actions of solving a problem

$ git add <file>
$ git commit -m “NAME solves Chapter_Name/Question_Name”
$ git push origin NAME
```

### Using the System for Subsequent Times
The student fetches his branch and merge with `master` branch to update the problems. The early fetching-and-merging workflow is based on the assumption that the admin is not updating the questions on the `master` branch when the students are working on the questions.
```bash
$ git clone username@servername:Desktop/git_server/Problems-submissions.git
$ cd Problems-submissions
$ git fetch origin NAME # fetching personal branch that contains previously submitted solution
$ git checkout NAME # switching to personal branch
$ git merge master # include new problems pushed by instructor

... # actions of solving a problem

$ git add <file>
$ git commit -m “NAME solves Chapter_Name/Question_Name”
$ git push origin NAME
```