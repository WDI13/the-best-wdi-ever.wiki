## Give some examples of what you could define in a Rails model.
Inheritance
```
class Artist < Person
  has_many :works
  validates :name, presence: true

end
``` 
Associations
Validations
```
class Artist < ActiveRecord::Base
  has_many :works
  validates :name, presence: true

end
``` 



## What is ORM in Rails?
Object Relational Mapping is a programming technique for converting data between incompatible type systems.
For example, Active Record transforms data in SQL tables into objects, that can be accessed using Ruby object notation.

## What is TDD?
Test-driven development (TDD) is a software development process that relies on the repetition of a very short development cycle: 
1: Write Test = (initially failing) automated test case is written that defines a desired improvement or new function.
2: Run Test
3: Write Code = the minimum amount of code to pass that test
4: Run Test
5: If test fails, go back to Step 3. If test passes, go back to Step 1 (new test)

[](## Give some examples of what you could define in a Rails model. Inheritance ``` class Artist < Person   has_many :works   validates :name, presence: true  end ```  Associations Validations ``` class Artist < ActiveRecord::Base   has_many :works   validates :name, presence: true  end ```     ## What is ORM in Rails? Object Relational Mapping is a programming technique for converting data between incompatible type systems. For example, Active Record transforms data in SQL tables into objects, that can be accessed using Ruby object notation.  ## What is TDD? Test-driven development (TDD) is a software development process that relies on the repetition of a very short development cycle:  1: Write Test = (initially failing) automated test case is written that defines a desired improvement or new function. 2: Run Test 3: Write Code = the minimum amount of code to pass that test 4: Run Test 5: If test fails, go back to Step 3. If test passes, go back to Step 1 (new test)  http://www.agiledata.org/images/tddSteps.jpg)