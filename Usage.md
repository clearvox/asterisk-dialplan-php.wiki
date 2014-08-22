# Usage

To make a Dialplan we first need an instance of the Dialplan class. This is the main holder classes for all
lines you will add.

The Dialplan requires a name. This, in Asterisk, is the name found in []. It also requires the first line
to be added.

Every Dialplan requires atleast 1 line.

### Dialplan

```php
$dialplan = new Dialplan('example_context', $line)
```

### Lines

There are a few types of lines, for now we will just use the typical ExtenLine. The ExtenLine requires a pattern, string or number to match, the priority and the application tied with that line.

In this example, we are just assigning a number for the exten line, set to priority 1 and we pass the Application we want.

```php
$line = new ExtenLine('100', 1, $application)
```

### Applications

Every line requires a specification of an Application. In the above line, lets issue a Dial application.
Different Applications have different methods, check that Applications class to find everything you have access to.

```php
$application = new Dial('SIP', 'phone1')
```

### String Representations

The Dialplan class, all Lines and Applications have a toString method to easily turn that class to the Asterisk string.

The above code for ExtenLine would output the following.

```php
echo $line->toString()
// outputs
// exten => 100,1,Dial(SIP/phone1)
```

Using the toString method on the Dialplan class will prepare the entire Dialplan in string form.
The above Dialplan would look like this.

```php
echo $dialplan->toString();
// outputs
// [example_context]
// exten => 100,1,Dial(SIP/phone1)
// 
```
__Dialplan::toString will also include line breaks "\n"__