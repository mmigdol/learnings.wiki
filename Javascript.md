# Type coercion
A colleague submitted a PR that contained a comparison like:

`if (parseInt(stringA, 10) === -1 && parseInt(stringB, 10) <= 1 `

I "knew" this explicit parsing wasn't necessary, but I always need a refresher on how exactly the non-strict comparison type coercion works in JS.  Specifically, whether LHS/RHS mattered in these comparisons, and what assumptions could we make if either of the strings was empty or null.

I found a great reference [here](https://www.freecodecamp.org/news/js-type-coercion-explained-27ba3d9a2839/).

And of course, any discussion of Javascript type weirdness would be incomplete without a reference to [Wat](https://www.destroyallsoftware.com/talks/wat).