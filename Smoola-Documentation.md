
Smoola is an object orientend language like `Java`. 

There is a main class in this language which has a `main` method. This method executes at first.

Codes of this language contained in a file with `.sml` postfix.

### General Structure

A program in Smoola language contains these parts : 
* Main Class
    * main Method
* Other Classes 
    * Variable Declarations 
    * Method Declarations

A simple Smoola program be like this : 
```
class​ ​Test​{
    def ​main​(): ​int​{
        writeln((​new​ BabyTest()).testMethod(​1​,​2​));
        ​return​ 0;
    }
}

class​ ​BabyTest​{
​    var​ test1: ​int​[];
    ​var​ test2: boolean;
​    def ​testMethod​(f1: ​int​, f2: ​int​) : ​int​{
​​    ​    var​ i: ​int​;
​    ​    i = ​0​;
​    ​    test1 = ​new​ ​int​[​10​];
​​    ​    while​(i <> ​10​){ 
​    ​    ​    test1[i] = i;
        }
​​    ​    if​(test1[​1​] == ​1​) then
​    ​    ​    test2 = ​true​; 
​    ​    ​else​ {
​    ​    ​    test2 = ​false​; 
​    ​    } ​
​    ​    return​ test2; 
​    }
}
```

### Syntactic Rules

* This language is case sensetive.
* `tab` and `space` doesn't  change output of program.

### Comment
Comment in this language implement by `#` character. like python.
```
class​ ​Test​{  
	​def​ ​main​(): int{
		writeln((new Class1()).testMethod(​“hi there!”​));
		return​ 0;  
		# This is a comment!
	}
}
```

### Rules For Naming Classes, Variables and Methods
All Classes, Variables and Methods name should follow these rules :
* Just contains of `A...Z,a...z,_,0...9` characters.
* Doesn't start with `0...9`.
* Doesn't similar to `reserved words`

`reserved words` are : 
||||||
|--|--|--|--|--|
|  boolean| string | int |class|def|
|then|if|writeln|extends|var
|this|false|true|while|else
|new|return
|||||||
* Name of every class is unique .
* Name of every method in one class, is unique. ( In fact this language  does'nt support `MethodOverloading`)
* Name of every variable in one scope is unique. This language powered by `static scpoing`.

### Class And Method


