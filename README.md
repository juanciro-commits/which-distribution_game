# Which distribution is it?

A quiz game for learning to recognize which probability distribution fits a real situation. You read a short story, see what X is, and choose the distribution. There is nothing to calculate.

## How to play

1. Choose **Easy** or **Hard**.
2. Answer 10 questions. You can click an option, or press its number and then Enter. You can go back and change an answer before the end.
3. See your score and all 10 questions, each with your answer, the correct answer and the reason in plain words.

If two distributions fit, choose the more specific one. For example, one yes-or-no try is a Bernoulli, even though it is also a Binomial with n = 1.

## Levels

| | Easy | Hard |
|---|---|---|
| Questions in the pool | 50 | 50 |
| Options per question | 4 | 5 |
| Hints | Shape and possible values of each option | None |
| Distributions | Bernoulli, Binomial, Geometric, Poisson, Uniform, Discrete Uniform, Normal, Exponential | Harder cases of the easy ones, plus Negative Binomial, Hypergeometric, Multinomial, Gamma, Beta, Lognormal, Weibull, Chi-square, Student's t, F, Pareto |

Each game draws 10 questions at random from the level you chose. Questions you haven't seen come first, and no distribution is the answer more than twice in a game.

The game also has a study page with all 19 distributions: when to use each one, which values X can take, its shape and its notation.

## Run it

Download `index.html` and open it in a browser. There is nothing to install. The page loads one font from Google Fonts, and without internet it uses a font from your computer.

## Put it online with GitHub Pages

1. Create a repository and upload `index.html` and `README.md` to its top level. On a free GitHub account the repository must be public.
2. Go to **Settings**, then **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose your branch (usually `main`) and the `/(root)` folder, then click **Save**.
5. After a few minutes the game is at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

## Change or add questions

Everything is in `index.html`. Search for `const EASY` or `const HARD` and add a line like this one:

```js
{a:"poi", d:["exp","bin","uni"], s:"The story.", x:"what X is", w:"Why the answer fits."},
```

- `a` is the correct distribution and `d` holds the wrong options (3 for easy, 4 for hard).
- The short codes, such as `poi` and `exp`, are listed under `const DISTS`.

## Saved data

Your best scores and the questions you have already seen are saved only in your own browser. Nothing is sent anywhere.
