```js
import {Parser} from 'cst';

const code = `if (x) x++;`;

const parser = new Parser(...) // See Parser options - https://github.com/cst/cst/wiki/Parser-options

const cst = parser.parse(code);

// TODO
```
