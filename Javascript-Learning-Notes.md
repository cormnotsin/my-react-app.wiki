### Array Manipulation
- push: adds item to the end of an array
- pop: removes the last item in an array
- shift: will remove the variables of the array in the exact order they were inserted in
- unshift: inserts at the beginning of an array
- splice(index, number to splice)

### Conditions
`if (confirm("Are you John Smith?"))
{
    console.log("Hello John, how are you?");
} else {
    console.log("Then what is your name?");
}`

This prompts the user with a window they must interact with.

Three types of pop-up boxes
`confirm("Hi!");
prompt("Bye!");
alert("Hello");`

### Objects
`var personObject = {
    firstName : "John",
    lastName : "Smith"
}
personObject.age = 23;
personObject["salary"] = 14000;`

You can keep building onto an object after it's created without declaring the new attribute.

`for (var member in personObject)
{
    if (personObject.hasOwnProperty(member))
    {
        console.log("the member " + member + " of personObject is " + personObject[member])
    }
}`

search for a property within an object using this method.