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
	new cst.Token('Keyword', 'var'),
	new cst.Token('Whitespace', ' '),
    new VariableDeclarator([
		new Identifier([
			new cst.Token('Identifier', 'a'),
		]),
		new cst.Token('Whitespace', ' '),
		new cst.Token('Punctuator', '='),
		new cst.Token('Whitespace', ' '),
		new NumericLiteral([
			new cst.Token('Numeric', '1')
		]),
	]),
	new cst.Token('Whitespace', '\n'),
]);

program.prependChild(VD)
console.log(program.getSourceCode())

// now –
/*
var a = 1
var b = 2
var c = 3
*/
