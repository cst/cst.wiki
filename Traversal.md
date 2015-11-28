
### Select Tokens by Type
```js
import {Parser} from 'cst';

const code = `if (x) x++;`;

// See Parser options - https://github.com/cst/cst/wiki/Parser-options
const parser = new Parser();

const tree = parser.parse(code);

// Get all Punctuators
tree.selectTokensByType('Punctuator').forEach(token => {
  console.log(token.value);
});

```
```
(
)
++
;
```

### Select Tokens by Value
```js
import {Parser} from 'cst';

const code = `if (x) x++;`;

// See Parser options - https://github.com/cst/cst/wiki/Parser-options
const parser = new Parser();

const tree = parser.parse(code);

// Get all left parentheses (which is only one :-)
tree.selectTokensByValue('(').forEach(token => {
  console.log(token.value);
});

```
```
(
```
