Thanks a lot for contributing! ❤️🎉 Here's a quick guide to get you started:

## Guidelines
- It's a good idea to open an issue first so we can discuss the changes you want to make
- Please work on a branch (look who's talking)
- Commits and PRs should be as small as possible and do one thing
- [Commit style](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53)
- Write tests for your code

## Setup
```bash
git clone https://github.com/matthias-t/postcss-positioning.git
```
```
cd postcss-positioning
```
```
npm install
```

## General
- Read the [internal documentation](https://github.com/matthias-t/postcss-positioning/wiki/Internal-documentation)
- `postcss-positioning` uses [Babel](https://github.com/babel/babel) to build, [Jest](https://github.com/facebook/jest) to test and [ESLint](https://github.com/eslint/eslint) to lint.
- Source code is in `src/`
- Tests are in `test/`
- Babel builds from `src/` into `js/`
- Tests import the code in `js/`
- `postcss-positioning` does not parse CSS lengths, but operates on strings. It lets `postcss-calc` do the parsing and simplifying work.

## Scripts
#### Build, test and lint
> Run this every time before you commit
```
npm run checks
```
#### Build
```
npm run build
```
#### Build and test
> Note: running the build before the tests is mandatory because the tests test the build.
```
npm run test
```
#### Lint
```
npm run lint
```


