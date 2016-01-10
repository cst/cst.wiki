It is kinda tough for moment - 
```js
import {Parser} from 'cst';
import {Token} from 'cst';
import {types} from 'cst';

let Property = types.Property;
let Identifier = types.Identifier;

let code = `({a: b})`; // So called "Important line"!

let program = new Parser().parse(code);
let expression = program.body[0].expression;
let parentheses = expression.lastChild;

expression.insertChildBefore(new Token('Punctuator', ','), parentheses);
expression.insertChildBefore(new Token('Whitespace', ' '), parentheses);

// Now we have this thing - ({a: b, })

// Now a complicated bit (which will be improved in the future)...

// For every "Node" we need a special constructor,
// like "Property" or "Identifier".
// 
// And you need to pass array to them, since there might different length
// of tokens in them.
// 
// Punctuators or whitespaces do not have to be so 
let prop = new Property([
    new Identifier([new Token('Identifier', 'c')]),
    new Token('Punctuator', ':'),
    new Token('Whitespace', ' '),
    new Identifier([new Token('Identifier', 'd')]),
]);

expression.insertChildBefore(prop, parentheses);
console.log(program.sourceCode); // - ({a: b, c: d})

```