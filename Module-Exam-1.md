# Git Commands
### Git init 
Creates an empty Git repo in a specified directory. It will create a .git directory in the current (or specified) directory and put everything that git needs to treat this directory as a repository inside.

### Git clone (repo)
Clones a Git repo onto the local machine. The repo can be located on the local filesystem or on a remote machine via HTTP or SSH.

### Git config user.name (name)
Defines the name of the author to be used for all commits in the current repo.

### Git add (directory)
Stage all changes in (directory) for the next commit.

### Git status
Lists which files are staged, unstaged and untracked.

### Git log
Displays the entire commit history using the default format.

### Git diff
Show unstaged changes between your index and working directory

# Inheritance and Overloading
### Subclasses
* Classes can be declared as subclasses using the _**extends**_ keyword
* Subclasses inherit variables and methods from its _**superclass**_
* A class can only extend one other class **(Single Inheritance)**
* A method accepting objects of type Animal would also accept an instance of any subclasses as well **(Polymorphism)**

### Shadowed Variables
* Variables can have the same name depending on the scope in which we are working. 
* Shadowed variables can have their type changed.
* When we do this we don't replace the variables, we mask them.
* The methods will see the variable type that is declared in that particular scope
     * The methods of the Super class will see the original variable --> _**(int sum;)**_
     * The methods of the subclass will see the variable that has been masked in that particular scope --> _**(double sum;)**_

### Overloaded Methods
* Methods that have the same name but a different number or type of arguments.
* **Better Explanation: **Overloading looks like more than one function with the same name but if you include the rest of the signature in the name then its just a way of defining multiple functions that have some part of their signature (i.e. their name) in common.

### Overriding Methods
**Overriding**
* Overriding is having multiple versions of the exact same function name and signature, then choosing which to use based on the languages rules.  In the case of Java, we use the object type at runtime to decide (so-called dynamic dispatch).  

**The Final Keyword**
* The final modifier declares that an instance method can't be overridden in a subclass, and it won't be subject to dynamic binding
* Final can also be applied to an entire class meaning that the class cannot be subclassed.

**Static and Dynamic Dispatch**
* Method calls such as **_x.add();_** are called dispatches
* Static is anything that happens at compile-time and dynamic is anything that happens at run-time.
* When there is an inheritance hierarchy we must choose which actual add method is used.  
* If only compile-time information is used to make this decision, it is static dispatch.  If run-time information is used, it is dynamic dispatch.

**Subtyping**
* When a class is declared, a subclass can also be declared using the extends keyword.
* This subclass then inherits all methods and variables from the super (parent) class, which can be used within the subclass.
* Subtyping means that one type is related in some way to another type.
* In OO languages, we use inheritance to create subtypes.  I.e. A class (A) that inherits from a super class (B) creates a type (A) that is a subtype of B.

The following properties are inherited by subclasses:
* Static Methods
* Methods
* Field Names

**Types and Classes**
* A class defines a type.  All the objects we create from that class are then members of that type.63




Exam Notes:
Git Stash
Overriding
How Java assigns a default value to instance variables
