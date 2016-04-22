Source controll process based on [github flow](http://scottchacon.com/2011/08/31/github-flow.html) should be used

Before creating Pull-Request all tests should be executed locally
Views should be inspected on mobile devices 


# Test running
in src directory

`
node_modules/.bin/chimp --watch --compiler=coffee:coffee-script/register --ddp=http://localhost:3000 --path=tests/cucumber/features
`