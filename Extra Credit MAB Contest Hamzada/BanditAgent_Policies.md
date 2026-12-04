# BanditAgent Policies — Notes

## Table of Contents
- [Common structure](#common-structure)
- [Shared helpers](#shared-helpers)
- [Baseline: `equal_weights`](#baseline-equal_weights--split-evenly)
- [TODO 1: `randomize`](#todo-1-randomize--random-split)
- [TODO 2: `eps_greedy`](#todo-2-eps_greedy--mostly-the-best-arm)
- [TODO 3: `softmax`](#todo-3-softmax--better-arms-get-more)
- [TODO 4: `ucb`](#todo-4-ucb--bonus-for-the-less-tried)
- [TODO 5: Comparison](#todo-5-comparison)
- [Bonus: Thompson Sampling](#bonus-thompson-sampling)
- [How to read the results table](#how-to-read-the-results-table)

---

## Common structure

Every policy does the same job:

```
state (what happened so far)     →   policy   →   p_actions (how to split traffic today)
[(imp_0, act_0), (imp_1, act_1), …]                [p_0, p_1, …]   (n numbers, sum = 1)
```

- **Input:** `state` = list of `(impressions, actions)` per arm, from `env.get_state()`.
- **Output:** `p_actions` = the share of customers each arm gets, passed to `env.step(p_actions)`.
- The agent **never sees `true_ps`**. It only sees the counts.
- `BanditAgent.__init__` can stay as `pass`: the env already keeps the counts and passes them in through `state` every time.

The only real difference between policies is **how they balance explore vs. exploit**.

---

## Shared helpers

Every policy needs the counts and the observed rates, so put these in the class once:

```python
    # Helper: turn state [(impressions, actions), ...] into numpy arrays
    def _counts(self, state):
        impressions = np.array([s[0] for s in state], dtype=float)
        actions = np.array([s[1] for s in state], dtype=float)
        return impressions, actions

    # Helper: observed conversion rate of each arm (0 if never pulled)
    def _rates(self, state):
        impressions, actions = self._counts(state)
        return np.divide(actions, impressions, out=np.zeros_like(actions), where=impressions > 0)
```

---

## Baseline: `equal_weights` ⚖️ Split evenly

**Idea:** give every arm the same share, forever.

```python
    def equal_weights(self, state):
        p_actions = np.array([1/len(state) for i in range(len(state))])
        return p_actions
```

Example: 4 arms → `[0.25, 0.25, 0.25, 0.25]` every day.

| ✅ Strengths | ❌ Weaknesses |
|---|---|
| Dead simple | **Never learns** — ignores `state` completely |
| Every arm gets plenty of data → good, fair estimates of every arm | Wastes most traffic on bad arms (only 1/n goes to the best arm) |
| This is basically a classic A/B test | Regret grows linearly forever |

**Use it as:** a baseline to beat. If your policy can't beat this, something is wrong.

---

## TODO 1: `randomize` 🎲 Random split

**Idea:** draw n random weights, then divide by their sum so they add up to 1.

```python
    def randomize(self, state):
        n = len(state)
        w = np.random.random(n)       # n random weights in [0, 1)
        p_actions = w / w.sum()       # normalize so they sum to 1
        return p_actions
```

Example: random weights `[0.2, 0.5, 0.3, 0.8]` (sum 1.8) → divide by 1.8 → `[0.11, 0.28, 0.17, 0.44]`.

| ✅ Strengths | ❌ Weaknesses |
|---|---|
| Trivial to write | **Never learns** — also ignores `state` |
| Pure exploration: every arm keeps getting data | On average it's the same as `equal_weights`, just noisier |
| | No reason to use it in practice |

**Use it as:** another baseline. "Pure exploration, zero exploitation."

---

## TODO 2: `eps_greedy` 🎯 Mostly the best arm

**Idea:** split traffic into two parts:
- **ε (e.g. 10%)** → spread evenly over all arms (**explore**)
- **1 − ε (e.g. 90%)** → give to the arm with the highest observed rate (**exploit**)

ε **decays every step** (`× gamma`), because the longer we play, the more confident we are and the less we need to explore. It never goes below `end_eps`.

$$\varepsilon_t = \max(\text{end\_eps},\ \text{start\_eps} \cdot \gamma^t)$$

```python
    def eps_greedy(self, state, t, start_eps=0.3, end_eps=0.01, gamma=0.99):
        n = len(state)
        # exploration rate decays over time, but never below end_eps
        eps = max(end_eps, start_eps * gamma**t)
        best = np.argmax(self._rates(state))       # arm with the highest observed rate
        p_actions = np.full(n, eps / n)             # explore: eps spread evenly over all arms
        p_actions[best] += 1 - eps                  # exploit: the rest goes to the best arm
        return p_actions
```

Example: n = 4, ε = 0.25, arm 3 is best → every arm gets 0.0625, then arm 3 gets an extra 0.75 → `[0.0625, 0.0625, 0.0625, 0.8125]`.

| ✅ Strengths | ❌ Weaknesses |
|---|---|
| Easy to understand and to code | Explores **blindly**: the 2nd-best arm and the worst arm get the same tiny share |
| Actually learns: most traffic goes to the current best | All-or-nothing on "best": a tiny lead in rate gets the whole 1 − ε |
| One clear knob (ε) for explore vs. exploit | If ε decays too fast, it can lock onto a lucky wrong arm |
| Decay means less waste later on | Needs tuning (`start_eps`, `end_eps`, `gamma`) |

**Use it when:** you want something simple that works reasonably well.

---

## TODO 3: `softmax` 🌡️ Better arms get more

**Idea:** turn the rates into probabilities with the softmax formula:

$$P(A_i) = \frac{e^{rate_i/\tau}}{\sum_j e^{rate_j/\tau}}$$

- **High τ (temperature)** → all arms get similar shares (**explore**)
- **Low τ** → the best arm gets almost everything (**exploit**)
- τ **decays every step**, like ε, but never below `end_tau`

```python
    def softmax(self, state, t, start_tau=1e-1, end_tau=1e-4, gamma=0.9):
        # temperature decays over time, but never below end_tau
        tau = max(end_tau, start_tau * gamma**t)
        rates = self._rates(state)
        # subtract the max before exp() to avoid overflow (doesn't change the result)
        z = np.exp((rates - rates.max()) / tau)
        p_actions = z / z.sum()
        return p_actions
```

> ⚠️ **Overflow trap:** when τ = 0.0001, `rate/τ` is huge (0.16 / 0.0001 = 1600) and `e^1600` overflows to `inf`.
> Fix: subtract the max rate first. The result is identical because the extra factor $e^{-\max/\tau}$ appears in both the numerator and denominator and cancels out.

| ✅ Strengths | ❌ Weaknesses |
|---|---|
| **Smart exploration**: the 2nd-best arm gets more than the worst arm | Very sensitive to τ — rates here are small (0.12–0.16), so τ must be tiny to tell them apart |
| Smooth: small differences in rate → small differences in traffic | Needs tuning (`start_tau`, `end_tau`, `gamma`) |
| Gave the best result in our simulation | Overflow risk if you forget the max-subtraction trick |
| | Doesn't consider **how sure** we are (100 pulls and 10,000 pulls are treated the same) |

**Use it when:** arms are close in quality and you want exploration focused on the promising ones.

---

## TODO 4: `ucb` 📈 Bonus for the less-tried

**Idea:** "optimism in the face of uncertainty". Give each arm a score = **rate + bonus**, then send **100%** of traffic to the arm with the highest score.

$$score_i = rate_i + \sqrt{\frac{2\ln(\text{total pulls})}{impressions_i}}$$

- Arm pulled **rarely** → small `impressions` → **big bonus** → it gets a chance
- Arm pulled **a lot** → small bonus → score ≈ its real rate
- The bonus comes from **Hoeffding's inequality**: it's an upper bound on how good the arm *could* still be.

```python
    def ucb(self, state, t):
        n = len(state)
        impressions, _ = self._counts(state)
        p_actions = np.zeros(n)
        # any arm never pulled yet -> try it first (its bonus would be infinite)
        if (impressions == 0).any():
            p_actions[np.argmin(impressions)] = 1.0
            return p_actions
        total = impressions.sum()                   # total pulls so far ("t" in the UCB formula)
        bonus = np.sqrt(2 * np.log(total) / impressions)
        best = np.argmax(self._rates(state) + bonus)
        p_actions[best] = 1.0                       # deterministic: all traffic to the top arm
        return p_actions
```

> ⚠️ **Two traps:**
> 1. An arm with `impressions = 0` → division by zero. Fix: try that arm first.
> 2. `t` in the UCB formula means **total number of pulls**, not the step number. Using the step `t` directly breaks at `t = 0` (`log(0) = -inf`), so we use `impressions.sum()` instead.

| ✅ Strengths | ❌ Weaknesses |
|---|---|
| **No tuning parameters** at all | **Deterministic**: sends a whole batch (~400 customers) to one arm per step, which is clumsy with batched traffic |
| Explores **on purpose**: uses *uncertainty*, not randomness | The bonus is conservative → keeps exploring for a long time |
| Strong theoretical guarantee (regret grows only like log t) | Slower than softmax / ε-greedy in our simulation |
| Never permanently ignores an arm | |

**Use it when:** you don't want to tune anything and you have many steps.

---

## TODO 5: Comparison

Setup: 4 arms with true rates `[12%, 13%, 15%, 16%]` (best = 16%), ~400 customers per step, 250 steps, **averaged over 20 runs** (seeds 0–19), values at the last step (t = 249). See [How to read the results table](#how-to-read-the-results-table) at the bottom.

| Policy | `total_rate` | `opt_impressions_rate` | `regret_rate` | `regret` (lost purchases) |
|---|---|---|---|---|
| equal_weights | 14.01% | 25.0% | 0.0200 | 1992 |
| randomize | 14.02% | 25.1% | 0.0202 | 2017 |
| eps_greedy | 15.67% | 85.9% | 0.0028 | 277 |
| **softmax** | **15.82%** | **93.0%** | **0.0012** | **123** |
| ucb | 15.18% | 57.5% | 0.0079 | 790 |

**Winner: `softmax`** (lowest regret in all 20 runs), then `eps_greedy`.
- `softmax` caveat: in 1 of 20 runs it locked onto the wrong arm (τ decays fast → commits early). Its worst run (15.00%) was below ε-greedy's worst (15.45%).
- `equal_weights` and `randomize` are worst because they never learn.
- `ucb` is slower because its bonus is cautious and it keeps exploring for longer.
- Results depend on the parameters (ε, τ, γ). Different settings can change the ranking.

### Cheat sheet

| Policy | Explores how? | Learns? | Knobs to tune | One-word personality |
|---|---|---|---|---|
| `equal_weights` | Always, evenly | ❌ | none | Lazy |
| `randomize` | Always, randomly | ❌ | none | Chaotic |
| `eps_greedy` | Randomly, ε of the time | ✅ | ε, γ | Practical |
| `softmax` | More for better arms | ✅ | τ, γ | Sensible |
| `ucb` | More for *uncertain* arms | ✅ | none | Curious |

---

## Bonus: Thompson Sampling

Not a TODO, but listed in the notebook (policies 6–7).

> ⚠️ **Contest note:** on a 64-combo fake server with 950 scored pulls, Thompson Sampling (flat prior) scored clearly **lower** than ε-greedy and softmax in every scenario tested — it explores too much when there are many arms and few pulls. Use ε-greedy for the contest unless your own tests say otherwise.

**Idea:** keep a **Beta distribution** for each arm's true rate: `Beta(1 + actions, 1 + impressions − actions)`. Draw one sample from each arm's Beta and pick the arm with the highest sample.
- **Deterministic version:** sample once → 100% to the winner.
- **Stochastic version:** sample many times → each arm's share = how often it won.

```python
    def thompson(self, state, n_sims=1000):
        impressions, actions = self._counts(state)
        # n_sims samples of each arm's possible true rate
        samples = np.random.beta(1 + actions, 1 + impressions - actions, size=(n_sims, len(state)))
        wins = np.bincount(samples.argmax(axis=1), minlength=len(state))
        p_actions = wins / n_sims       # share = how often each arm was the best
        return p_actions
```

| ✅ Strengths | ❌ Weaknesses |
|---|---|
| No tuning parameters | Needs a bit of Bayesian background (Beta distribution) |
| Explores based on **real uncertainty** (like UCB) but smoothly (like softmax) | Slightly more computation (sampling) |
| Usually one of the best in practice | |
| Naturally handles batched traffic (stochastic version) | |

---

## How to read the results table

**All values are at the last step (t = 249) and cumulative from the first step.** Over 250 steps × ~400 customers, that's about **100,000 customers** in total.

Reference points: always using the best arm gives **16%** (the ceiling); an even split gives **(12+13+15+16)/4 = 14%**.

### 1. `total_rate` — what % of customers bought ⬆️ higher is better
$$\text{total\_rate} = \frac{\text{all purchases}}{\text{all customers}}$$
- softmax **15.82%** → about **15,820** of ~100,000 customers bought.
- equal_weights **14.01%** → about **14,010** bought.
- Softmax is almost at the 16% ceiling.

### 2. `opt_impressions_rate` — what % of customers went to the best arm ⬆️ higher is better
$$\text{opt\_impressions\_rate} = \frac{\text{customers sent to the best arm}}{\text{all customers}}$$
- softmax **93%** → 93 of every 100 customers went to the best arm.
- equal_weights **25%** → 4 arms split evenly, so the best arm only gets 1/4.
- ucb **57.5%** → still spends a lot of customers trying other arms.

Tells you **how fast the agent found the best arm and how confidently it committed to it.**

### 3. `regret_rate` — conversion rate lost ⬇️ lower is better
$$\text{regret\_rate} = \text{rate of the best arm} - \text{total\_rate}$$
"How much higher would our rate be if we had always used the best arm?"
- equal_weights **0.0200** → 16% − 14% = lost **2 percentage points**.
- softmax **0.0012** → lost only **0.12 percentage points**.

### 4. `regret` — number of purchases lost ⬇️ lower is better (the most important one)
$$\text{regret} = \text{regret\_rate} \times \text{all customers}$$
"How many more sales would we have made by always using the best arm from day one?"
- equal_weights: 0.02 × 100,000 ≈ **~2,000 sales lost**.
- softmax: 0.0012 × 100,000 ≈ **~123 sales lost**.
- → softmax loses about **16× less** than an even split.

### 🧭 All four tell the same story

| | equal_weights 😴 | softmax 🏆 |
|---|---|---|
| Sold | 14.0% | 15.8% (close to the 16% ceiling) |
| Sent to the best arm | 25% | 93% |
| Sales lost | ~2,000 | ~123 |

**More customers to the best arm → more sales → less regret.** If you only look at one number, look at **`regret`**: it counts actual lost sales.

> ⚠️ In the code, "best arm" means the arm with the highest **observed** rate (`get_rate`), not the highest `true_p`. Numbers can differ slightly from hand calculations with 16%, but they're fine for comparing policies.

> ℹ️ Rerunning the plot cells in the notebook gives slightly different numbers (one random run, not an average of 20), but the ranking should stay the same.
