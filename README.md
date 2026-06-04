# Summer Chores Exercise

A JavaScript exercise that demonstrates asynchronous programming using both nested callbacks and Promises.

The program simulates a person completing a series of summer chores in order. After each chore, there is a chance they become too tired and fall asleep, preventing the remaining chores from being completed.

## Concepts

- Callback functions
- Callback hell
- Promises
- Promise chaining with `.then()`
- Error handling with `.catch()`
- `setTimeout()`
- `Math.random()`

## Files

- `callbackVersion.js` — Completes chores using nested callback functions, demonstrating callback hell.
- `promiseVersion.js` — Completes the same chores using Promises and promise chaining for cleaner asynchronous code.

## Run

```bash
node callbackVersion.js
node promiseVersion.js
