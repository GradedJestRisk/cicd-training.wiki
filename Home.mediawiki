Welcome !

CI requires:
* developer
** write unit test code
** write code, and run it against test code
** send code and test code to SCM on a feature branch
* integration server, on feature branch
** perform quality check (code quality, test coverage)
** build a new version
** run unit/integration test code against it
* developer
** submit pull request
* integration server
** try to merge feature branch into temporary branch
** build a new version
** run unit/integration test code against it
** prepare code review
* team
** run code review
** approve pull request 
* integration server
** merge feature branch into master
** run unit/integration test code against it
** build a new version
** publish a new version in a repository

CD requires:
* deployment server
** watch for new version in a repository
** deploy it an en environment (test or production)
