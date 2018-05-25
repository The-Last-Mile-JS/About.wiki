![Admin](https://img.shields.io/badge/For-admin-green.svg)<br>
To set up the coding system, the three main steps are:
- [setting up the Git server](#gitserver).
- [activating the Git update hook for checking students' submitted codes](#updatehook).
- [setting up backend code checker and folders that contain test cases](#testcasesfolder).

After setting up the coding system, the admin needs to:
- [control access to branches](#access)
- [create problems](#problems)
- [create test cases for the questions in the backend and the downloadable code runner](#testcases)
- [push questions into the Git repository](#pushquestions)

<a name="gitserver"></a>
## Setting up the Git Server 
Assuming that you want to host the Git repository of coding problems on a server called *servername* that you have ssh access to, and you want to store the repo under the *Desktop/git_server* directory.
```bash
$ git clone https://github.com/The-Last-Mile-JS/Problems-Submissions.git # clone the repository
$ git clone --bare Problems-Submissions Problems-Submissions.git  # create a bare repository
$ mkdir git_server
$ scp -r Problems-Submissions.git username@servername:Desktop/git_server # putting the bare repo to the server
```

<a name="updatehook"></a>
## Activating the Git Update Hook for Checking Submitted Codes
1. Replace the *update.sample* file in the *git_server/Problems-Submissions.git/hooks* folder with the [*update*](https://github.com/The-Last-Mile-JS/Server-side-update-hook/blob/master/update) file.
2. Run `chmod 755 update` to make the *update* hook executable.

<a name="testcasesfolder"></a>
## Setting up Backend Code Checker and Folders that Contain Test Cases
```bash
# setting up backend code checker
$ git clone https://github.com/The-Last-Mile-JS/Server-side-update-hook.git
$ scp -r Server-side-update-hook/backend_code_runner git_server/Problems-Submissions.git # assuming that the cloned repository is in the same directory as git_server

# setting up folders which contain test cases
$ cd git_server/Problems-Submissions.git
$ mkdir unit_tests # all the unit tests are put into this folder
```

## How the Final Directory of Git Server Looks Like
The final _git_server_ folder will have the following structure (only important subfolders or files are shown)
```
/git_server
|___/Problems-Submissions.git
    |____/backend_code_runner
         |____backend_code_runner.js
    |____/branches
    |____config
    |____description
    |____HEAD
    |____/hooks
         |____update
         |____...
    |____/info
    |____/objects
    |____packed-refs
    |____/refs
    |____/unit_tests
         |____...(future test cases)
```
---
<a name="access"></a>
## Access to branches
Git ssh server cannot restrict branch access. However, when the server is hosted on GitLab, the admin should restrict writing access of students to the `master` branch and the reading/writing access to other students' branches. In other words, the student can **only** pull from the `master` branch and pull/push to the branch with his name.<br>

<a name="pushquestions"></a>
## Admin pushing questions to the master branch
```bash
$ git clone username@servername:Desktop/git_server/Problems-submissions.git admin
$ cd admin

... # actions of adding/modifying/deleting questions

$ git add <file>
$ git commit -m “[add/modify/delete] Chapter_Name/Question_Name”
$ git push origin master
```