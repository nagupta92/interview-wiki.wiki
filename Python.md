[Difference between Python 2 and Python 3](#Difference-between-**Python-2-and-Python-3**--)<br>
[What is pickling and unpickling and why it is used](#What-is-pickling-and-unpickling-and-why-it-is-used)<br>
[Libraries-of-Python](#Libraries-of-Python)

### Difference between **Python 2 and Python 3** -
The print function
Very trivial, and the change in the print-syntax is probably the most widely known change, but still it is worth mentioning: Python 2’s print statement has been replaced by the print() function, meaning that we have to wrap the object that we want to print in parantheses.
Python 2 doesn’t have a problem with additional parantheses, but in contrast, Python 3 would raise a SyntaxError if we called the print function the Python 2-way without the parentheses.

[More info ....](https://sebastianraschka.com/Articles/2014_python_2_3_key_diff.html)

### What is pickling and unpickling and why it is used 
Pickling: It is a process where a Python object hierarchy is converted into a byte stream.
Unpickling: It is the inverse of Pickling process where a byte stream is converted into an object hierarchy.

[More info ...](https://www.geeksforgeeks.org/pickle-python-object-serialization/)

### Dynamically Typed Language
Python is a dynamically typed language , Python is really flexible. Dynamic typing means that runtime objects (values) have a type, as opposed to static typing where variables have a type. Python Variables have no type. Only the object that a variable references has a type. Variables are simply names pointing to objects. var = 5 makes the variable name var to refer to the integer 5. Later, var = "hello" makes the variable name var to refer to a string containing "hello". Static typed languages would have you declare int var and then var = 5, but assigning var = "hello" would have been a compile time error. This means there are no hard rules on how to build features, and you'll have more flexibility solving problems using different methods.

[More info](http://net-informations.com/python/iq/usedfor.htm)

### Decorators 
 Decorators are a very powerful and useful tool in Python since it allows programmers to modify the behaviour of function or class. Decorators allow us to wrap another function in order to extend the behaviour of the wrapped function, without permanently modifying it.

[More info](https://www.geeksforgeeks.org/class-as-decorator-in-python/)

**Can we have more than one decorators for a class - YES**

### Passing parameters or argument in function 

Call by Value 
The most common strategy is the call-by-value evaluation, sometimes also called pass-by-value. This strategy is used in C and C++, for example. In call-by-value, the argument expression is evaluated, and the result of this evaluation is bound to the corresponding variable in the function. So, if the expression is a variable, a local copy of its value will be used, i.e. the variable in the caller's scope will be unchanged when the function returns.
Call by Reference
In call-by-reference evaluation, which is also known as pass-by-reference, a function gets an implicit reference to the argument, rather than a copy of its value. As a consequence, the function can modify the argument, i.e. the value of the variable in the caller's scope can be changed. The advantage of call-by-reference consists in the advantage of greater time- and space-efficiency, because arguments do not need to be copied. On the other hand this harbours the disadvantage that variables can be "accidentally" changed in a function call. So special care has to be taken to "protect" the values, which shouldn't be changed. 
Many programming language support call-by-reference, like C or C++, but Perl uses it as default.

[More info](https://www.python-course.eu/passing_arguments.php) 

### Libraries of Python 
1. Request
2. Scrapy
3. Pandas
4. Numpy
5. Scipy
6. SQLAlchemy 
7. Nose
8. Sympy
9. IPython
10. Standard Python Lib

[More Info](https://data-flair.training/blogs/python-libraries/)

### Tools used in Python Dev 
1. PyCharm Community
2. Postman

### Memory Management in Python
Memory management in Python involves a private heap containing all Python objects and data structures. ... On top of the raw memory allocator, several object-specific allocators operate on the same heap and implement distinct memory management policies adapted to the peculiarities of every object type.

[More info](https://docs.python.org/3/c-api/memory.html)

### Monkey Patching Or Dynamic behavior at runtime

refers to Dynamic modifications of a class or module at run-time

[More Info ...](https://www.geeksforgeeks.org/monkey-patching-in-python-dynamic-behavior/)

### Unhashable object

An object is hashable if it has a hash value which never changes during its lifetime (it needs a hash() method). A list is unhashable because its contents can change over its lifetime. TypeError: unhashable type: 'list' usually means that you are trying to use a list as an hash argument.

[More info](https://help.semmle.com/wiki/display/PYTHON/Unhashable+object+hashed)

### Advantage and disadvantage of python
It is Popular Language now a days.
The Python language has diversified application in the software development companies such as in gaming, web frameworks and applications, language development, prototyping, graphic design applications, etc. This provides the language a higher plethora over other programming languages used in the industry. 

[More Info](https://medium.com/@mindfiresolutions.usa/advantages-and-disadvantages-of-python-programming-language-fd0b394f2121)

### Ansible

Ansible maintains a single code base that runs on both Python 2 and Python 3 because we want Ansible to be able to manage a wide variety of machines. ... controller-side code - code that runs on the machine where you invoke /usr/bin/ansible.

### OWASP 
OWASP is a Python Securities Project that aims at creating a hardened version of python that makes it easier for security professionals and developers to write applications more resilient to attacks and manipulations.
[More Info](http://www.pythonsecurity.org/)

### Negative index 

Negative index is used in python to index starting from the last element of the list, tuple or any other container class which supports indexing. -1 refers to the last index, -2 refers to the second last index and so on.Apr 21, 2018

### Python generator
Python generators are a simple way of creating iterators. All the overhead we mentioned above are automatically handled by generators in Python.

[More Info](https://www.programiz.com/python-programming/generator)

### Python slice()
        * start - starting integer where the slicing of the object starts.
        * stop - integer until which the slicing takes place. The slicing stops at index stop - 1.
        * step - integer value which determines the increment between each index for slicing.

### Global Interpreter Lock (GIL)

A global interpreter lock (GIL) is a mechanism used in computer-language interpreters to synchronize the execution of threads so that only one native thread can execute at a time. An interpreter that uses GIL always allows exactly one thread to execute at a time, even if run on a multi-core processor.

[More Info](https://www.geeksforgeeks.org/what-is-the-python-global-interpreter-lock-gil/)

### _Is Python multithreaded how thread works_
### _Python Inheritance_
### _Can we overload function in python inheritance_