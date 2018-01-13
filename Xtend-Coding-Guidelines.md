### Accessing static variables ###

bad: 
```java
MyClass.STATIC_VARIABLE

```

good:
```java
MyClass::STATIC_VARIABLE

```

### Add/Remove Objects To/From List ###

bad: 
```java
list.add(object)
list.remove(object)

```

good:
```java
list += object
list -= object
```

### Compare Objects ###

bad: 
```java
object.equals(otherobject)
```

good:
```java
object == otherobject
```

### Avoid Unnecessary Typecasting (If possible) ###

bad: 
```java
list.filter(typeof(class))

```
good:
```java
list.filter(class)
```
bad: 
```java
method(subclass as superclass)

```
good: 
```java
method(subclass)
```