# Prerequistes
Install [node.js](https://nodejs.org/en/) 

Install [cucumber.js](https://github.com/cucumber/cucumber-js) 

# Getting started
Create math.feature file in folder features

`module.exports = function() {
  ///// Your World /////

  // set this.World to your custom world (optional)
  var CustomWorld = function() {};

  CustomWorld.prototype.variable = 0;

  CustomWorld.prototype.setTo = function(number) {
    this.variable = parseInt(number);
  };

  CustomWorld.prototype.incrementBy = function(number) {
    this.variable += parseInt(number);
  };

  this.World = CustomWorld;

  ///// Your step definitions /////

  // use this.Given(), this.When() and this.Then() to declare step definitions
  this.Given = this.When = this.Then = this.defineStep;

  this.Given(/^a variable set to (\d+)$/, function(number) {
    this.setTo(number);
  });

  this.When(/^I increment the variable by (\d+)$/, function(number) {
    this.incrementBy(number);
  });

  this.Then(/^the variable should contain (\d+)$/, function(number) {
    if (this.variable != parseInt(number))
      throw new Error('Variable should contain ' + number +
        ' but it contains ' + this.variable + '.');
  });
}
`

Create math.js file in folder features/step_definitions describing the feature

`module.exports = function() {
  ///// Your World /////

    // set this.World to your custom world (optional)
  var CustomWorld = function() {};

  CustomWorld.prototype.variable = 0;

  CustomWorld.prototype.setTo = function(number) {
    this.variable = parseInt(number);
  };

  CustomWorld.prototype.incrementBy = function(number) {
    this.variable += parseInt(number);
  };

  this.World = CustomWorld;

  ///// Your step definitions /////

  // use this.Given(), this.When() and this.Then() to declare step definitions
  this.Given = this.When = this.Then = this.defineStep;

  this.Given(/^a variable set to (\d+)$/, function(number) {
    this.setTo(number);
  });

  this.When(/^I increment the variable by (\d+)$/, function(number) {
    this.incrementBy(number);
  });

  this.Then(/^the variable should contain (\d+)$/, function(number) {
    if (this.variable != parseInt(number))
      throw new Error('Variable should contain ' + number +
        ' but it contains ' + this.variable + '.');
  });
}
`



