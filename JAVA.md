SOURCE: https://google-styleguide.googlecode.com/svn/trunk/javaguide.html#s4.1-braces

# Braces 
* Braces are used with if, else, for, do and while statements, even when the body is empty or contains only a single statement.
* Line break before the opening brace.
* Line break after the opening brace.
* Line break before the closing brace.
* Line break after the closing brace if that brace terminates a statement or the body of a method, constructor or named class. 
     
EXAMPLE:
```
    if(something == true)
    {
        doSomething();
    }
    else
    {
       ...
    }
```

#One statement per line 
* Each statement is followed by a line-break.

#One variable per declaration 
* Every variable declaration (field or local) declares only one variable: declarations such as int a, b; are not used.

#Class names 
* Class names are written in **UpperCamelCase**.
* Class names are typically nouns or noun phrases. For example, Character or ImmutableList. Interface names may also be nouns or noun phrases (for example, List), but may sometimes be adjectives or adjective phrases instead (for example, Readable).

#Method names 
* Method names are written in **lowerCamelCase**.
* Method names are typically verbs or verb phrases. For example, sendMessage or stop.