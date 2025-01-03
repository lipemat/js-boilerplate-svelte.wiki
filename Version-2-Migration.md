# Version 2
Version 2 is using ESLint version 9 so all ESLint configurations must be updated to the eslint.config.js structure. The migration guide [may be found here](https://eslint.org/docs/latest/use/configure/migration-guide).

## Specific To @lipemat Packages
1. Must use version 4+ of `@lipemat/eslint-config`.
2. Must kill `.eslintrc` file in favor of a `esling.config.mjs` file with the following contents

```js
import config from '@lipemat/eslint-config';

export default [
	...config,
	{
		rules: {
			'@wordpress/i18n-text-domain': [ 'error', {
				allowedTextDomain: [ 'lipe' ],
			} ],
		},
	}
];

```