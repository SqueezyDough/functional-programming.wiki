# Weekly reports

<details>
<summary> Weekly report 1 </summary>

## Client challenge
Create a data visualisation that covers the entire collection

## Angles of approach
- Create a map that shows type variety
- Focus on expeditions (data available?)
- Let them create their own graph

## Chosen angle: Type variety
A visualisation that shows all the different type of items. It starts as a single sphere but can be transformed to show different categorical layouts/ordering like a map, materials, size?. Clicking on a type shows all items of that type (+ chosen filter).

<details>
<summary> Data </summary>

### Required data
* Type
* Long/lat
* Image
* Description

### Optional data
* Culture
* Material
* Size

### Categories
* Clothes
* Jewellery
* Gear
* Weapons
* Photo's
* Pots

</details>

## Data cleaning
I have cleaned up the favourite books column from the survey. 

### Create an array from a string
#### split()

To split a string you can use the split function which separates a string into an array on the passed argument. An normal split function looks like this:
```
const string = "a, b, c"
string.split(,)

// -> [a, b, c]
```

This line of code splits the string on every newline in the string. This is perfect if you want to split on a single character.

#### Regular expressions
To split on multiple character you are going to need a regular expression (regex). Regex holds a pattern that checks if it can find a match in a string. Regex's will get quite complex rather easily, because you can use special characters to look for complex patterns. 

Here is an example from [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions):

> `/\d+(?!\.)/` matches a number only if it is not followed by a decimal point. The regular expression `/\d+> >>(?!\.)/.exec("3.141")` matches '141' but not '3.141'.

Things like this make regular expressions really powerful, but also hard to learn. I'm not an expert on the matter myself, but I can make simple regex's as I have also done to build a better split function.

In its simplest form a regex that looks for a newline looks like this `/\n/g`. The patterns to look for are between the slashes(/). The g option afterwards means you are looking globally so through the entire string.
If you want to include more characters to your regex you should add a pipe (|). So if I also want to look for a comma (,) the regex looks like `/\n|,/g`. I have used this idea to extend my split function. This is my version:

```
// splits a string using 1 or more separators
function splitString (string, ...separators) {
    let regEx = new RegExp(separators.join("|"))
    return string.split(regEx)
}

let surveyArray = utils.splitString(surveyString, "\n")
```

#### Spread syntax
My function takes to parameters. It wants a string and some separators. I use to spread syntax because I don't need to know how many characters you pass to the function as arguments. It could be 0, 1 or 100. A spread syntax is always an array, regardless of the amount of passed arguments.

`let surveyArray = utils.splitString(surveyString, "\n", ",", ";")`

Next, I create a new regex using the separators. Because it is an array I have to use the join function to create a single string my regex can use. However, as previously mentioned a to look for multiple characters a pipe character needs to be in between the two characters. Therefore I add it in my join function to place it in between every value from the array.

### Clean the array
#### map()
A map function is almost the same as a foreach but returns another array instead of changing the original. This is perfect for functional programming, because you don't want side-effects to happen. Because I now have an array due to my split function, I can now use a map to do something with the results.

My function is defined like this:
```
function cleanArray (array, filterOptions, library) {
   ...
}
```

It takes 3 parameters, but the last one it optional.


</details>



