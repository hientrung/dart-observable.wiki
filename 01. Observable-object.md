# Observable
An object observable should be has functions:
- Contains current value, it can be String, int, double, bool, even an object.
- Previous value to check value has been changed.
- When its value changed, it will notify to all listener/function callback to execute something.
- Current status of value is valid or invalid, if value is invalid then it must has a info to description.

### Create observable
With initial value.
```dart
var a = Observable('');
```
With type only, the initial value is null.
```dart
var a = Observable<String>();
```
### Get/Set current value
```dart
a.value;
a.value = 'test';
```
The `Type` of `value` is determined at create object.
### Listen on value changed
Use `listen` or `changed` to register a callback function that will be execute after value changed.  
The `listen` is also execute callback after register, `changed` is not .
```dart
//this will print `a.value` and every time it changed
a.listen(() {
  print(a.value);
});
//this only print `a.value` in next, every time it changed
a.changed(() {
  print(a.value);
});
```
For now, it only support callback with no parameters.  
In future, it can be support parameters for current, old values.

Almost, we want to listen and callback on observable object lifetime, but also we want to have a function to stop callback in some case. Thus, we will use a Subscription object that return from `listen` and `changed`
```dart
var sub = a.listen(() {
  //do something
});
sub.dispose();//stop listen
```
### Validate value
Use property `isValid` to process validation. This property is also an observable that listen on `value` and auto update its status, thus we can listen on `isValid` too.
```dart
//setup a validator use to check value
a.isValid.validator = ValidatiorRequired();
//get status value is valid or not
a.isValid.value;
//get message of validation
a.isValid.message;
```
There are some built-in Validator, see its [document](../Validator).  
To make better performance, the object `isValid` is only created and run/re validate if you have to use it (listen or get status).
### Others
- `oldValue`: get previous value
- `modified`: get status value has changed
- `notify()`: in-case you're observable for an object (List, Map, ...) then you should call notify() after you update object, because the `value` can not know object child's changed
```dart
var l = <String>[];
var a = Observable(l);
l.add('test');
a.notify();//should call notify because List has new child

//the code below is change object, so it also called notify() too
a.value = ['test'];
```