# Branching
Very simplified control process based on [github flow](http://scottchacon.com/2011/08/31/github-flow.html) should be used:
* Master branch is used for production
* Develop branch is used for staging
* Each release get new branch with version name

This means that in the beginning of sprint new branch is created and all development should be done there. 

Before creating Pull-Request all tests should be executed locally
Views should be inspected on mobile devices 


# Test running
in src directory

`
node_modules/.bin/chimp --watch --compiler=coffee:coffee-script/register --ddp=http://localhost:3000 --path=tests/cucumber/features
`