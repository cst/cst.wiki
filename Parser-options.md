- **sourceType**: Indicate the mode the code should be parsed in

    Type: `String`

    Values: `"script"`, `"module"`

    Default: `"module"`


- **strictMode**: Parse in the strict mode

    Type: `Boolean`

    Default: `true`

- **allowHashBang**: See https://en.wikipedia.org/wiki/Shebang_(Unix) i.e. `#!/usr/bin/env node` 

    Type: `Boolean`

    Default: `true`

- **ecmaVersion**: JavaScript version

    Type: `Number`

    Default: `Infinity`

- **experimentalFeatures**: Enabled features

    Type: `Object`

    Default:
    ```js
    {
        'es7.asyncFunctions': true,
        'es7.classProperties': true,
        'es7.comprehensions': true,
        'es7.decorators': true,
        'es7.doExpressions': true,
        'es7.exponentiationOperator': true,
        'es7.exportExtensions': true,
        'es7.functionBind': true,
        'es7.objectRestSpread': true,
        'es7.trailingFunctionCommas': true
    }
    ```

- **languageExtensions**: Non-standardized JavaScript features

    Type: `Object`

    Default: 
    ```js
    {
        jsx: true,
        flow: true
    }
    ```
    Possible properties include: `jsx`, `flow`, [`gritDirectives`](https://www.chromium.org/developers/web-development-style-guide), [`appleInstrumentationDirectives`](https://developer.apple.com/library/watchos/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/UIAutomation.html)

### Example

```js
import {Parser} from 'cst';

new Parser({
  strictMode: false
});
```