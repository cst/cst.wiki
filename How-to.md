```js
import {Parser} from 'cst';

const code = `if (x) x++;`;

// See Parser options - https://github.com/cst/cst/wiki/Parser-options
const parser = new Parser(...);

const cst = parser.parse(code);

// TODO
```
