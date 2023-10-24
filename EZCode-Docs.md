# EZCode

## Syntax

<details open>
<summary><strong>Directory</strong></summary>

- [Await](#await)
- [BringTo](#bringto)
- [Clear](#clear)
- [Destroy](#destroy)

</details>

The complete EZCode Syntax. Ordered by alphabetical order. For quick Syntax, also see [README.md](https://github.com/JBrosDevelopment/EZCode/blob/master/README.md).

### Await

The `await` keyword is used to delay the program. It can be used in two ways. One, `await milliseconds` where `milliseconds is a number, will delay the program by the inputted time.
```
var tick 100
loop true {
    await tick
}
```
This is a common use of the await keyword. The next way the await keyword can be used is with an argument `await argument` where argument is a boolean value. See [arguments](#arguments) for details.

### BringTo

The `bringto` keyword brings a control to the front or back of the display. There is `bringto front controlName` and `bringto back controlName`. 
```
shape player
bringto front player
```
A common use of the `bringto` keyword is to make sure the control added is sent to the front. Or if there is a background that is declared after another control, to send the background to the back.

### Clear

The `clear` keyword is used to clear the console. It can be used by itself, or have an [argument](#arguments) after it `clear argument`.
```
print Input Your Name
var _input : input console
clear
print Welcome, `_input`
```
This code will ask for the name of the user, clears the console, and then welcomes the user. This is an ordinary use of the keyword `clear`.

### Destroy

The keyword `destroy` is used to destroy a control. When an object is destroyed, it can never be accessed again. An error will occur if it is trying to be accessed. `destroy controlName` is the correct syntax, but there is also `destroy controlName argument`. This will only destroy the control if the [argument](#arguments) is `true`.

## Not finished

Still working on the docs... please to the README.md in the main repository for any information. If further assistance is needed, please put it in the discussion boarded