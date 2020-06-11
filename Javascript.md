# Type coercion
A colleague submitted a PR that contained code like
`if (parseInt(stringA, 10) === -1 && parseInt(stringB, 10) <= 1 `
I "knew" this explicit parsing wasn't necessary, but I always need a refresher on how exactly the non-strict comparison type coercion works in JS.  I found a great reference [here](https://www.freecodecamp.org/news/js-type-coercion-explained-27ba3d9a2839/).