## Resources

- [Slides by Wes Bos](http://wesbos.github.io/ES6-Talk/#1)
- [ES6 overview by ponyfoo](https://ponyfoo.com/articles/es6)

## Learn

### New types of variables

let & const are block-scoped i.e live only inside {}

`let x;`

const vars can't be changed, but their properties can

    const wes = {
        age: 0,
        weight: 7
    }
    wes.age = 1;

###  Templates

    const dog = "bob";
    const age = 17;
    console.log("My dog's name is ${dog} and he is ${age} years old");
    
Also you can run js in braces

`"2 * 2 = ${2 * 2}";`

You can use a function too

`"lambda = ${lambda(15.4)}";`

You can lop in templates

    var html = `
        <ul>
            ${dogs.map(dog => `
            <li>
                ${dog.name} is ${dog.age} dog years old.    
            </li>
            ` )}
        </ul>
    `;
You can use terner

    const title = `<p>${song.name} - ${song.title} ${song.featuring ? `(Feat ${song.featuring})` : null}</p>`

### Functions

default params

    function calculateBill(price, tax=0.13, tip=0.15){
        return price + (price * tax) + (price * tip);
    }

Arrow functions

    var fullNames = names.map( (name) => {
        return `${name} bos`;
    });

As in coffeescript one arg can be without params, automatic returns last expression. Can return multiple objects

`var fullNames = names.map(name => ({first: name, last: 'bos'}));`

with arrow functions it automaticly binds this with parent this

method definition

    var modal = {
        create() {
            // function body
        },
        open() {
            // function body
        },
        close() {
            // function body
        }
    }

Create 3 vars in one shot

`const {first, twitter, city} = person;`

Rename while destructure

`const {tweeter:twit, facebook:fb} = wes.links.social;`

Swap walues

`[current, after] = [after, current];`

Return multiple values and expand it

`const {EUR, GPB, AUD, MEX} = convertCurrency(100);`

### Sets (like python sets)

    const students = new Set();
    students.add('wes');
    // or
    const students = new Set(['wes', 'kate']);
    students.size;
    students.delete('wes');
    students.clear(); // empty
    students.has('wes'); // true or false

### ES6 for loop

    for(const student of students){
        console.log(student);
    }

### Array includes

`[1, 2, 3].includes(2); // true`
