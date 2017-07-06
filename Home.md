# Groovy - Things to Remember !!
## Basics
#### Default data types
Integer can be int, long, BigInteger based on size of number, decimal is by default BigDecimal
```groovy
println 1.class
println 10000000000.class
println 10000000000000000000.class
println 1.2.class
print 'a'.class
```
```
class java.lang.Integer
class java.lang.Long
class java.math.BigInteger
class java.math.BigDecimal
class java.lang.String
```
#### Groovy Truth
```groovy
if(1==1)  print "T" else print "F"
if(1==0)  print "T" else print "F"
if([1,3]) print "T" else print "F"
if([])    print "T" else print "F"
if('xyz') print "T" else print "F"
if('')    print "T" else print "F"
```
`TFTFTF`

#### Constructor 
Constructor can be used to initialise partial values <br>
```groovy
Person person = new Person(first:"Shikhar", last : "Sharad", age:24)
```
#### Elvis Operator 
```groovy
a = a != null ? a : "Default"
a = a ? a : "Default"
a = a ?: "Default"
```
#### Safe Navigation Operator
```java
Person p = new Person()
if( p.address != null ) {
    Address address = p.address
    address.first = "1234 Main"
}
```
```groovy
def address = p?.address
assert address == null
```

#### Integer Division
```groovy
def intDiv = 9 / 2
println intDiv
println intDiv.class
println 9.intdiv(2)
```
```
4.5
class java.math.BigDecimal
4
```

#### GDK Methods
```groovy
20.times { print '-' }
1.upto(10) { print it + " " }
10.downto(1) { print it + " " }
0.step(1,0.2) { print it + " " }
```
```
--------------------
1 2 3 4 5 6 7 8 9 10 
10 9 8 7 6 5 4 3 2 1 
0 0.2 0.4 0.6 0.8
```

#### Operator Overloading (+)
```groovy
class Account {
    BigDecimal balance
    Account plus(Account other) {
        new Account( balance: this.balance + other.balance )
    }
    String toString(){
        "Account Balance: $balance"
    }
}
Account savings = new Account(balance:100.00)
Account checking = new Account(balance:500.00)
println savings
println checking
println savings + checking
```
```
Account Balance: 100.00
Account Balance: 500.00
Account Balance: 600.00
```

#### String Evaluation
```groovy
name = 'Shikhar'
println "Hi $name"
println 'Hi $name'
println "1+1 = ${1+1}"
```
```
Hi Shikhar
Hi $name
1+1 = 2
```

## Collections
#### Ranges
```groovy
println 1..10
println 1..<10
println 'a'..'e'

Date today = new Date()
Date twoDaysLater = today + 2
println today..twoDaysLater

enum Day {
    Sun, Mon, Tue, Wed, Thu, Fri, Sat
}
println Day.Mon..Day.Thu
```
```
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
[1, 2, 3, 4, 5, 6, 7, 8, 9]
[a, b, c, d, e]
[Sun Nov 13 18:04:48 IST 2016, Mon Nov 14 18:04:48 IST 2016, Tue Nov 15 18:04:48 IST 2016]
[Mon, Tue, Wed, Thu]
```

#### Lists
```groovy
 0. List nums = [1,2,3,6,7,9,4,5,3,6,8,9]
 1. nums.push(99)
 2. nums = nums + 7
 3. nums << 66
 4. nums.pop()
 5. nums.removeAt(0)
 6. nums = nums - 3 //all occurrences are removed 
 7. println nums.getAt(0..3)
    nums << [3,4,5]
 8. nums << [1,2]
 9. nums = nums.flatten()
10. println nums.findAll { it % 2  }
11. println nums.getAt(0..5)
12. println nums.reverse()
13. println nums.sort() //modifies actual list
14. println nums.unique() //modifies actual list
```
```
 0. [1, 2, 3, 6, 7, 9, 4, 5, 3, 6, 8, 9]
 1. [1, 2, 3, 6, 7, 9, 4, 5, 3, 6, 8, 9, 99]
 2. [1, 2, 3, 6, 7, 9, 4, 5, 3, 6, 8, 9, 99, 7]
 3. [1, 2, 3, 6, 7, 9, 4, 5, 3, 6, 8, 9, 99, 7, 66]
 4. [1, 2, 3, 6, 7, 9, 4, 5, 3, 6, 8, 9, 99, 7]
 5. [2, 3, 6, 7, 9, 4, 5, 3, 6, 8, 9, 99, 7]
 6. [2, 6, 7, 9, 4, 5, 6, 8, 9, 99, 7]
 7. [2, 6, 7, 9]
 8. [2, 6, 7, 9, 4, 5, 6, 8, 9, 99, 7, [3, 4, 5], [1, 2]]
 9. [2, 6, 7, 9, 4, 5, 6, 8, 9, 99, 7, 3, 4, 5, 1, 2]
10. [7, 9, 5, 9, 99, 7, 3, 5, 1]
11. [2, 6, 7, 9, 4, 5]
12. [2, 1, 5, 4, 3, 7, 99, 9, 8, 6, 5, 4, 9, 7, 6, 2]
13. [1, 2, 2, 3, 4, 4, 5, 5, 6, 6, 7, 7, 8, 9, 9, 99]
14. [1, 2, 3, 4, 5, 6, 7, 8, 9, 99]
```

#### Maps
```groovy
name = [first:"Shikhar", last: "Sharad"]
println name.keySet().each { println "$it : ${name[it]}"}
```
```
first : Shikhar
last : Sharad
```

## Closures
#### Closure Parameters
```groovy
def foo = { println it }
foo('Shikhar')

def noparams = { -> println "no params..." }
noparams()

def sayHello = { String first, String last -> println "Hello, $first $last" }
sayHello("Shikhar","Sharad")

def greet = { String name, String greeting = "Hello" -> println "$greeting, $name" }
greet("Shikhar","Hi")
greet("Shikhar")

def concat = { String... args -> args.join('') }
println concat('abc','def')
println concat('abc','def','123','456')
```

```
Shikhar
no params...
Hello, Shikhar Sharad
Hi, Shikhar
Hello, Shikhar
abcdef
abcdef123456
```

#### Curry
```groovy
def log = { String type, Date createdOn, String msg -> 
    println "$createdOn [$type] - $msg"
}

log("DEBUG",new Date(),"This is my first debug statement...")

def debugLog = log.curry("DEBUG")
debugLog(new Date(), "This is another debug statement...")

def todayDebugLog = log.curry("DEBUG",new Date())
todayDebugLog("This is today's debug msg")
```
```
Wed Nov 23 15:56:39 IST 2016 [DEBUG] - This is my first debug statement...
Wed Nov 23 15:56:39 IST 2016 [DEBUG] - This is another debug statement...
Wed Nov 23 15:56:39 IST 2016 [DEBUG] - This is today's debug msg
```
Also available methods `rcurry` and `ncurry`.

#### Scopes
```groovy
class ScopeDemo {

    def outerClosure = {
        println this.class.name
        println owner.class.name
        println delegate.class.name
        def nestedClosure = {
            println this.class.name
            println owner.class.name
            println delegate.class.name        
        }
        nestedClosure()
    }

}

def demo = new ScopeDemo()
demo.outerClosure()
```
```
ScopeDemo
ScopeDemo
ScopeDemo
ScopeDemo
ScopeDemo$_closure1
ScopeDemo$_closure1
```

#### Delegates
```groovy
def writer = {
    append 'Dan'
    append ' lives in Cleveland'
}

def append(String s) {
    println "append() called with argument of $s"
}

StringBuffer sb = new StringBuffer()
writer.resolveStrategy = Closure.DELEGATE_FIRST
writer.delegate = sb
writer()
```
`Groovy is awesome`

## Control Structures
#### Switch Case
```groovy
def num = 32.3
switch( num ) {
    case 1 :
        println "One"
        break
   case 1..3 :
        println "in range 1..3"    
        break
    case [1,2,12] :
        println "num is in list [1,2,12]"
        break
    case Integer :
        println "num is an Integer"
        break
    case Float :
        println "num is a float"
        break
    default :
        println "default..."    
}
```
```
1 - One
2 - in range 1..3
12 - num is in list [1,2,12]
13 - num is an Integer
13.2f - num is a float
13.2 - default...
```