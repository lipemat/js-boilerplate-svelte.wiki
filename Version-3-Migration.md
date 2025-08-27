## Version 3

Version 3 is a major change from Webpack to Vite for compiling .svelte. A necessary change because version 5 of Svelte does not support HMR in Webpack. 

### Architecture Changes
1. Svelte is on on version 5 and your project must also be.
2. `start` and `dist` commands must now include the `lipemat-js-boilerplate-svelte dist` and `lipemat-js-boilerplate-svelte start` command respectively.
3. All entries for .svelte must be moved to a new `svelte-index.ts` file which serves as the single svelte entry.
4. The resulting "dist" files are compiled into a `dist-svelte` directory and must be enqueued from there.
   1. During dev
      1. Enqueue as a module
      2. Use the .ts extension for svelte-index.ts
   2. On prod
      1. Enqueue as standard js.
      2. Use the .ts extension for svelte-index.js

### ESLint Changes
ESLint is fully functional and will likely find a bunch of issues not previously detected. To continue linting, you will need to fix them.
