# Which distribution is it?

A quiz game for learning to recognize which probability distribution fits a real situation. You read a short story, see what X is, and choose the distribution. There is nothing to calculate.

**[Play it online](https://juanciro-commits.github.io/which-distribution_game/)**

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

The game is one HTML file, so GitHub can host it for free.

1. On GitHub, click **+** at the top right, then **New repository**. Name it `which-distribution`, set it to **Public**, and create it. On a free account, Pages only works with public repositories.
2. On the new repository's page, choose to upload files. Add `index.html` and `README.md`, then click **Commit changes**. Keep the name `index.html` and don't put it inside a folder.
3. Go to **Settings**, then **Pages** in the sidebar.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Choose the `main` branch and the `/(root)` folder, then click **Save**.
6. Wait a few minutes and open https://juanciro-commits.github.io/which-distribution/

If you see a 404 page, wait a little longer and check that `index.html` is at the top level of the repository.

To update the game later, upload the new `index.html` to the same place. The site updates by itself after a few minutes.

If you use another repository name or account, the address is `https://USERNAME.github.io/REPOSITORY/`. Change the link at the top of this file too.

## Change or add questions

Everything is in `index.html`. Search for `const EASY` or `const HARD` and add a line like this one:

```js
{a:"poi", d:["exp","bin","uni"], s:"The story.", x:"what X is", w:"Why the answer fits."},
```

- `a` is the correct distribution and `d` holds the wrong options (3 for easy, 4 for hard).
- The short codes, such as `poi` and `exp`, are listed under `const DISTS`.

## Saved data

Your best scores and the questions you have already seen are saved only in your own browser. Nothing is sent anywhere.
