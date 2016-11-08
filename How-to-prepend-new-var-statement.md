```js
const cst = require('cst');

// Just for convenience
const VariableDeclarator = cst.types.VariableDeclarator;
const VariableDeclaration = cst.types.VariableDeclaration;
const NumericLiteral = cst.types.NumericLiteral;
const Identifier = cst.types.Identifier;
const Token = cst.Token;

// Our code
const code = `var b = 2
var c = 3
`

// Parsing
let program = new cst.Parser().parse(code);

// For any other cases http://astexplorer.net/ is very helpful (use "babylon6" parser)
let VD = new VariableDeclaration([
	new Token('Keyword', 'var'),
	new Token('Whitespace', ' '),

    new VariableDeclarator([
		new Identifier([
			new Token('Identifier', 'a'),
		]),

		new Token('Whitespace', ' '),
		new Token('Punctuator', '='),
		new Token('Whitespace', ' '),

		// Yeah, a bit convoluted but that's is what we have in original babylon AST
		new NumericLiteral([
			new Token('Numeric', '1')
		]),
	]),
	new Token('Whitespace', '\n'),
]);

program.prependChild(VD)
console.log(program.getSourceCode())

// now –
/*
var a = 1
var b = 2
var c = 3
*/

```