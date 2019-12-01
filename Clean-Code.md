1) What is clean code?
Bad Code does too much-Clean code is focused, It should not be redundant, Reading code should be pleasant
Can be easily extended by any other developer , It should have minimal dependencies
Smaller is better, It should have unit and acceptance tests, It should be expressive
2)DRY Dont Repeat Yourself
When the dry principle has successfully been applied the modification of any single element of a system doesn't require a change in any
other logical unrelated elements
3) It's not the language that makes a program looks simple , but the programmer who makes the language appear simple.
Complex code is an out come of poor programming practises
4) Signs of dealing with BAD Code
Productivity decreses over time ,Every code change breaks other parts of the code, No change will be trival ,
High pressure for the team to increase productivity , Quality and performance will decline further 

5) Kind of Bad code scenarios
DRY =>Duplications:
Imposed Duplications
Inadvertent Duplications
Impatient Duplications
Inter Developer Duplications

6) Enforcing Dry and Kiss principles to ensure Code quality:
Set up regular code reviews
Choose tool to detect voilations
Fix existing voilations
Set up rule on CI

 7) Exception cases  of DRY:
 Performance reasons
 Reduce coupling i.e have seperate database connector in microservices instead of one shared
 Unit/Integrations test can have duplication for better expressiveness
 Auto generate dcode
 8) Code Quality metrics
 Importance of code quality metrics
 Cyclomatic complexity
 Lack of cohesion in methods
 Coupling between objects
 Code coverage
 Unit Test Success percentage 
 Duplicate code percentage 
 Technical Debt
Code comments percentage
Static code rules compliance

