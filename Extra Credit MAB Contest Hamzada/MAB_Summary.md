# Multi-Armed Bandit Summary (HW13 + Contest)

## Table of Contents
1. [What is this about?](#1-what-is-this-about)
2. [What do I actually need to do?](#2-what-do-i-actually-need-to-do)
3. [The HW13 notebook (no submission)](#3-the-hw13-notebook-no-submission)
4. [The Contest notebook (the real one, gives credit)](#4-the-contest-notebook-the-real-one-gives-credit)
5. [Class `Arm`](#5-class-arm)
6. [Class `MusketeerEnv`](#6-class-musketeerenv)
7. [Arm vs. Env vs. Agent](#7-arm-vs-env-vs-agent)
8. [The `BanditAgent` policies (short version)](#8-the-banditagent-policies-short-version)
9. [Simulation results & how to read them](#9-simulation-results--how-to-read-them)
10. [Contest game plan](#10-contest-game-plan)
11. [Python / NumPy cheat sheet for this code](#11-python--numpy-cheat-sheet-for-this-code)
12. [Common pitfalls (things that actually went wrong)](#12-common-pitfalls-things-that-actually-went-wrong)
13. [Glossary](#13-glossary)

### 📁 Files in this folder
| File | What it is |
|---|---|
| `CP203_HW13_MultiArmBandits.ipynb` | Practice notebook (Arm, Env, BanditAgent TODOs 1–5). Not submitted. |
| `Multi_arm_bandit_Contest_2026.ipynb` | The contest instructions + API examples. **This is what gives extra credit.** |
| `MAB_Summary.md` | This file: the big-picture explanation. |
| `BanditAgent_Policies.md` | Detailed notes on each policy: code, strengths, weaknesses, results. |

---

## 1. What is this about?

### 🎮 Think of it as a game

Imagine a **panel with 6 light switches**. Each switch can be ON or OFF.

```
[1: ON] [2: OFF] [3: ON] [4: OFF] [5: OFF] [6: ON]
```

After setting the switches, you press **"Try"**. The machine answers with one of:
- ✅ = 1 point
- ❌ = 0 points

**The secret:** some switch settings give ✅ often (say ~30% of the time), some almost never (say 5%). But **the machine never tells you which setting is good**. You have to find out by trying.

**Goal:** you can only press "Try" a limited number of times, and you want to collect **as many ✅ as possible**.

### 🤔 Why is it hard?

1. Try setting A 5 times → ✅✅❌❌❌. Hmm, looks good.
2. Try setting B 5 times → ❌❌❌❌❌. Bad.
3. **Now you must decide:** stick with A, or keep trying C, D, E?

- **Exploit (use what you know):** stick with A. But you might miss a better setting (A may have just been lucky).
- **Explore (try something new):** keep trying others. But you waste tries on bad settings.

**"Multi-Armed Bandit"** is the name of this problem: **how to split your tries so you get the most reward.**

> Why the name? A "one-armed bandit" is slang for a slot machine (one lever, and it steals your money like a bandit). "Multi-armed" = many machines to choose from.

In the real world, an "arm" = one version of a web page, and a "reward" = a customer buying something (a *conversion*).

---

## 2. What do I actually need to do?

1. **The HW13 notebook does NOT need to be submitted.** It's only for understanding.
2. **The Contest notebook is the real thing.** The game runs on the instructor's server and you play it with Python code.
   - Get your **token** (10 digits) from myCourseVille.
   - Write code that says "use these switches and try" over and over.
   - Play **2 rounds**, 1000 tries per round.
3. **Extra credit: 2–4 points.** Finishing gets you at least 2; more ✅ = higher rank = more points.

> **One-line summary:** write code that plays a guessing game to find the best switch setting, finish both rounds, get extra credit.

---

## 3. The HW13 notebook (no submission)

`CP203_HW13_MultiArmBandits.ipynb` is a practice notebook. The end of the file says:
**"You do not need to submit anything. This homework credits comes from participating in the MAB competition."**

| TODO | Method | Plain-language idea |
|:---:|---|---|
| 1 | `randomize` | Pick at random |
| 2 | `eps_greedy` (ε-greedy) | Mostly play the best arm so far, but with a small chance (ε) pick a random arm |
| 3 | `softmax` | Better arms get a higher chance of being picked, but other arms still get some chance |
| 4 | `ucb` (UCB) | Give a bonus to arms that have been tried less ("we don't know it well yet, so try it") |
| 5 | — | Compare the results: which method is best? |

---

## 4. The Contest notebook (the real one, gives credit)

`Multi_arm_bandit_Contest_2026.ipynb`

### The problem
Hamtaro's website has 6 switches (tweaks). Each can be ON or OFF, so there are **2⁶ = 64 combinations**. Each combination has a different (hidden) chance that a customer buys. (The tweak names are just flavor text; ignore them.)

### How to play
- Send a POST to `/update_state` saying which switches are ON, e.g. `"arms": [1, 3, 5]` = switches 1, 3, 5 ON, the rest OFF.
- `"times": 10` = use that setting 10 times.
- You get back a 0/1 result for each try (1 = customer bought).
- `GET /get_state` = see your full history (does **not** use up any tries).

### Rules
| Pulls | Scored? |
|---|---|
| 1–50 | ❌ No (free practice) |
| 51–1000 | ✅ Yes |
| — End of round 1: **all hidden probabilities are reshuffled** — | |
| 1001–1050 | ❌ No (free practice) |
| 1051–2000 | ✅ Yes |

- You must pull at least 51 times to be eligible.
- One token can pull **2000 times** in total.
- **Token** = two 5-digit scores in your myCourseVille portfolio, concatenated into 10 characters (pad with leading zeros if a score has fewer than 5 digits).
- Contest period: 2/12 – 7/12.

### ⚠️ Be careful
- Every time you run a cell with `update_state`, you **spend real tries that you cannot get back**.
- The example notebook has 2 cells with `times: 10`. Running the whole notebook wastes 20 tries.

### 💡 Why it's hard
There are 64 combinations, but only 50 free tries, so you can't even try each combination once for free. You need a strategy, e.g.:
- Estimate the effect of **each switch individually** instead of each of the 64 combinations.
- Use a bandit policy (ε-greedy worked best in our tests) to drop bad options quickly.
- Test your strategy on a local simulator first so you don't waste real tries.

---

## 5. Class `Arm`

### 🎰 `Arm` = one slot machine

This class **simulates one machine**. It stores the machine's secret probability and counts how many times it was played and how many times it paid out.

### The data it stores

| Attribute | Meaning | Changes over time? |
|---|---|---|
| `true_p` | The TRUE probability of reward 1 (the secret) | ❌ fixed |
| `impressions` | How many times this arm was pulled | ✅ +1 every pull |
| `actions` | How many of those pulls gave reward 1 | ✅ +1 when reward is 1 |

### Method by method

#### `__init__(self, true_p)` — build the machine
```python
def __init__(self, true_p):
    self.true_p = true_p
    self.reset()
```
- Saves the secret probability, e.g. `Arm(0.1)` = gives ✅ 10% of the time.
- Calls `reset()` to start the counters at 0.
- In real life you never know `true_p`. In a simulation we must set it, otherwise the machine wouldn't know how to generate random results.

#### `reset(self)` — clear the counters
```python
def reset(self):
    self.impressions = 0
    self.actions = 0
```
- `impressions` = number of pulls (how many customers saw this page version).
- `actions` = number of rewards (how many customers bought).

#### `pull(self)` — pull the lever once (the core of the class)
```python
def pull(self):
    self.impressions += 1
    res = 1 if np.random.random() < self.true_p else 0
    self.actions += res
    return res
```
Step by step:
1. `self.impressions += 1` → count one more pull.
2. `np.random.random()` → draw a random number uniformly in `[0, 1)`.
3. If that number is **less than** `true_p` → `res = 1` (✅), otherwise `res = 0` (❌).
4. `self.actions += res` → adds 1 only if we got ✅ (adding 0 changes nothing).
5. Return the result of this one pull.

> **Why does `< true_p` give exactly the right chance?**
> The random number is equally likely to land anywhere between 0 and 1. If `true_p = 0.1`, it lands in `[0, 0.1)` exactly 10% of the time. So ✅ happens 10% of the time — like flipping a weighted coin. This is called a **Bernoulli trial**.

Example of 5 pulls with `true_p = 0.1`:

| Pull | Random number | `< 0.1`? | `res` | `impressions` | `actions` |
|---|---|---|---|---|---|
| 1 | 0.73 | No | 0 | 1 | 0 |
| 2 | 0.05 | **Yes** | 1 | 2 | 1 |
| 3 | 0.41 | No | 0 | 3 | 1 |
| 4 | 0.98 | No | 0 | 4 | 1 |
| 5 | 0.22 | No | 0 | 5 | 1 |

#### `get_state(self)` — read the counters
```python
def get_state(self):
    return self.impressions, self.actions
```
Returns a tuple `(pulls, rewards)`.

#### `get_rate(self)` — observed conversion rate
```python
def get_rate(self):
    return self.actions / self.impressions if self.impressions > 0 else 0.
```
- **Observed rate** = rewards ÷ pulls. This is our **estimate** of `true_p`.
- If the arm has never been pulled (`impressions == 0`), return `0.` to avoid dividing by zero.

### 🧪 Example: what does `(100, 11)` mean?

```python
a = Arm(0.1)                    # an arm with true probability 10%
for i in range(100): a.pull()   # pull it 100 times
a.get_state()                   # → (100, 11)
```

- **impressions = 100** → pulled 100 times.
- **actions = 11** → 11 rewards (✅), 89 non-rewards (❌).
- As a website: **100 customers saw the page, 11 bought.**

| | Value |
|---|---|
| True probability (`true_p`) | 10% |
| Observed (`get_rate()`) | 11/100 = 11% |

**Close, but not exactly equal**, because it's random. Running it again could give `(100, 14)` or `(100, 5)`.

### 💡 The most important idea

| | What it is | Do we know it? |
|---|---|---|
| `true_p` | The arm's real probability | ❌ No (secret) |
| `get_rate()` | The rate we observe from playing | ✅ Yes |

**The whole game is guessing `true_p` from `get_rate()`.** The more you pull an arm, the closer its observed rate gets to the true value — but pulling more costs more tries.

> ⚠️ If arm A is really 10% and arm B is really 12%, and you only pull each 100 times, you might see A = 14 and B = 9. You'd wrongly think A is better. That's why we need smart strategies (ε-greedy, UCB, …) so we don't lock onto an arm that was just lucky.

---

## 6. Class `MusketeerEnv`

### 🧋 Story: a bubble-tea shop

The shop has **3 bubble-tea recipes**:
- Recipe 0: 10% of customers like it enough to buy
- Recipe 1: 12%
- Recipe 2: 13%

(These numbers are the **secret**. The owner doesn't know them.)

**Every morning** the owner (= us) decides: **"Today, what % of customers get each recipe?"**

**`MusketeerEnv` = a simulator of the whole shop.** It does only 3 things:
1. 🚪 **Let customers in** — about 400 per day.
2. 🧑‍🍳 **Send each customer to a recipe** — according to the split the owner chose.
3. 📒 **Keep the books** — how many cups each recipe sold and how many customers liked it.

> If `Arm` = **one machine**, then `MusketeerEnv` = **the whole casino**: many machines, plus customers arriving in batches.

### The data it stores

| Attribute | Meaning | Example |
|---|---|---|
| `true_ps` | List of true probabilities, one per arm (secret) | `[0.1, 0.12, 0.13]` |
| `avg_impressions` | Average number of customers per time step | `400` |
| `nb_arms` | Number of arms = `len(true_ps)` | `3` |
| `arms` | List of `Arm` objects | `[Arm(0.1), Arm(0.12), Arm(0.13)]` |
| `t` | Current time step (day number); starts at `-1` | `0, 1, 2, …` |
| `ds` | Log: a list with one dict of metrics per time step | `[{...}, {...}, …]` |

### Method by method

#### `__init__(self, true_ps, avg_impressions)` — open the shop
```python
def __init__(self, true_ps, avg_impressions):
    self.true_ps = true_ps
    self.avg_impressions = avg_impressions
    self.nb_arms = len(true_ps)
    self.reset()
```
- Saves the secret probabilities and the average traffic.
- Counts how many arms there are.
- Calls `reset()` to actually build the arms.

#### `reset(self)` — start the shop from scratch
```python
def reset(self):
    self.t = -1
    self.ds = []
    self.arms = [Arm(p) for p in self.true_ps]
    return self.get_state()
```
- `self.t = -1` → no day has happened yet. The first `step()` adds 1, so the first day is `t = 0`.
- `self.ds = []` → empty log.
- `[Arm(p) for p in self.true_ps]` → a **list comprehension**: make one `Arm` for each probability.
  With `true_ps = [0.1, 0.12, 0.13]` this is `[Arm(0.1), Arm(0.12), Arm(0.13)]`.
- Returns the initial state (all zeros).

#### `get_state(self)` — what the agent is allowed to see
```python
def get_state(self):
    return [self.arms[i].get_state() for i in range(self.nb_arms)]
```
- Asks every arm for its `(pulls, rewards)` and puts them in a list.
- Example: `[(248, 19), (85, 12), (77, 16)]`.
- **This is the ONLY information a strategy gets.** It never sees `true_ps`.

#### `get_rates(self)` — observed rate of every arm
```python
def get_rates(self):
    return [self.arms[i].get_rate() for i in range(self.nb_arms)]
```
- Example: `[0.077, 0.141, 0.208]`.

#### `get_impressions(self)` — how many customers arrive today?
```python
def get_impressions(self):
    return int(np.random.triangular(self.avg_impressions/2,
                                    self.avg_impressions,
                                    self.avg_impressions*1.5))
```
- Traffic isn't the same every day, so the number is random.
- `np.random.triangular(left, mode, right)` draws from a **triangular distribution**:
  - never below `left` = avg/2
  - never above `right` = avg × 1.5
  - most likely near `mode` = avg
- With `avg_impressions = 400`: between **200 and 600**, usually around **400**.

```
probability
    ▲
    │        /\
    │       /  \
    │      /    \
    │     /      \
    │    /        \
    └───┴────┴────┴───► customers
       200  400  600
```

- `int(...)` makes it a whole number (you can't have 412.7 customers).

#### `step(self, ps)` — one day passes (the heart of the class)
```python
def step(self, ps):
    self.t += 1
    impressions = self.get_impressions()
    for i in np.random.choice(a=self.nb_arms, size=impressions, p=ps):
        self.arms[i].pull()
    self.record()
    return self.get_state()
```
Step by step:
1. `self.t += 1` → move to the next day.
2. `impressions = self.get_impressions()` → e.g. 410 customers today.
3. `np.random.choice(a=self.nb_arms, size=impressions, p=ps)` → creates an array of `impressions` arm numbers, each one picked at random using the probabilities `ps`.
   - `a=3` means choose from `0, 1, 2`.
   - `size=410` means pick 410 times (once per customer).
   - `p=[0.6, 0.2, 0.2]` means arm 0 is picked 60% of the time, arms 1 and 2 20% each.
   - Result looks like `[0, 0, 2, 0, 1, 0, 2, 0, …]` (410 numbers).
   - **`ps` must add up to 1**, or NumPy raises an error.
4. `for i in …: self.arms[i].pull()` → for each customer, pull the arm they were sent to.
5. `self.record()` → write today's metrics into the log.
6. `return self.get_state()` → give the updated state back to the agent.

**`ps` is the only thing we (the agent) control.** Every TODO in `BanditAgent` is just a function that looks at the state and returns a good `ps`.

#### `record(self)` — write today's metrics into the log
```python
def record(self):
    d = {'t': self.t, 'max_rate': 0, 'opt_impressions': 0}

    for i in range(self.nb_arms):
        d[f'impressions_{i}'], d[f'actions_{i}'] = self.arms[i].get_state()
        d[f'rate_{i}'] = self.arms[i].get_rate()

        if d[f'rate_{i}'] > d['max_rate']:
            d['max_rate'] = d[f'rate_{i}']
            d['opt_impressions'] = d[f'impressions_{i}']

    d['total_impressions'] = sum([self.arms[i].impressions for i in range(self.nb_arms)])
    d['opt_impressions_rate'] = d['opt_impressions'] / d['total_impressions']
    d['total_actions'] = sum([self.arms[i].actions for i in range(self.nb_arms)])
    d['total_rate'] = d['total_actions'] / d['total_impressions']
    d['regret_rate'] = d['max_rate'] - d['total_rate']
    d['regret'] = d['regret_rate'] * d['total_impressions']
    self.ds.append(d)
```
What it does:
1. Start a dict `d` for today.
2. **Loop over every arm:**
   - Save its pulls (`impressions_i`), rewards (`actions_i`) and observed rate (`rate_i`).
     The `f'rate_{i}'` syntax makes keys like `'rate_0'`, `'rate_1'`, `'rate_2'`.
   - Keep track of the **best arm so far** = the arm with the highest *observed* rate. Remember its rate (`max_rate`) and how many pulls it got (`opt_impressions`).
3. **Compute the totals and metrics** (formulas below).
4. Append `d` to the log `self.ds`.

**All values are cumulative** (counted from day 0 up to today).

| Metric | Formula | Plain meaning | Want it |
|---|---|---|---|
| `total_impressions` | sum of all pulls | All customers so far | — |
| `total_actions` | sum of all rewards | All purchases so far | — |
| `total_rate` | `total_actions / total_impressions` | Our overall conversion rate | **high** |
| `opt_impressions_rate` | `opt_impressions / total_impressions` | % of customers sent to the best arm | **high** |
| `regret_rate` | `max_rate − total_rate` | Conversion rate lost by not always using the best arm | **low** |
| `regret` | `regret_rate × total_impressions` | **Number of purchases lost** | **low** |

> ⚠️ "Best arm" here means the arm with the highest **observed** rate (`get_rate`), not the highest `true_p`. Early on, with little data, it can point to the wrong arm.

#### `show_df(self)` — turn the log into a table
```python
def show_df(self):
    df = pd.DataFrame(self.ds)
    cols = ['t'] + [f'rate_{i}' ...] + [f'impressions_{i}' ...] + [f'actions_{i}' ...] + \
           ['total_impressions', 'total_actions', 'total_rate'] + \
           ['opt_impressions', 'opt_impressions_rate'] + \
           ['regret_rate', 'regret']
    df = df[cols]
    return df
```
- `pd.DataFrame(self.ds)` → each dict in the log becomes one row.
- `cols` just puts the columns in a readable order (note: `max_rate` is not shown).

### 🎬 Walk through one day (pretend only 10 customers, to keep it small)

**Morning** — the owner says:
```python
env.step([0.6, 0.2, 0.2])
```
→ "Today, 60% of customers get recipe 0, 20% get recipe 1, 20% get recipe 2."

**During the day** — the env does this:
```
Customer 1  → randomly sent to recipe 0 → pull() → ❌
Customer 2  → randomly sent to recipe 0 → pull() → ❌
Customer 3  → randomly sent to recipe 2 → pull() → ✅
Customer 4  → randomly sent to recipe 0 → pull() → ❌
Customer 5  → randomly sent to recipe 1 → pull() → ❌
...
Customer 10 → randomly sent to recipe 0 → pull() → ✅
```
(Recipe 0 shows up most because we gave it 60%.)

**Evening** — the owner checks the books (`get_state()`):
```
[(6, 1),   ← recipe 0: 6 cups sold, 1 customer liked it
 (2, 0),   ← recipe 1: 2 cups sold, 0 liked it
 (2, 1)]   ← recipe 2: 2 cups sold, 1 liked it
```

**Next morning** — look at the books, decide a new split → `step()` again → repeat.

### 🔁 The big picture: a loop

```
   ┌────────────────────────────────────────────┐
   │                                            │
   ▼                                            │
 Owner (Agent)                                  │
 looks at the books, decides ps = [?, ?, ?]     │
   │                                            │
   │ env.step(ps)                               │
   ▼                                            │
 Shop (Env)                                     │
 customers arrive → assigned → pull() → record  │
   │                                            │
   │ returns new books (get_state)              │
   └────────────────────────────────────────────┘
```

- **Env = the shop** (runs automatically; we don't change it).
- **Agent = the owner** (what we write in the `BanditAgent` TODOs).
- **`ps` is the only thing we control** = how to split customers (must sum to 1).
- The agent only sees `get_state()`. **It never sees `true_ps`.**

### 🗂️ Each method in shop terms

| Method | In the shop story |
|---|---|
| `__init__(true_ps, avg_impressions)` | Open the shop: how many recipes, how good each really is (secret), average customers per day |
| `reset()` | Clear the books, start over |
| `get_impressions()` | Randomly decide how many customers come today (avg/2 to avg×1.5, usually near avg) |
| `step(ps)` | **One day passes**, using the split the owner chose |
| `get_state()` | Read the books: `[(cups sold, customers who liked it), …]` |
| `get_rates()` | Like-rate of each recipe |
| `record()` | Write the daily summary (used to judge how good the owner is) |
| `show_df()` | Turn all daily summaries into a table |

### 📊 Real example: 3 days with a fixed `[0.6, 0.2, 0.2]` split

Raw output of `show_df()` (rounded):

| t | rate_0 | rate_1 | rate_2 | imp_0 | imp_1 | imp_2 | act_0 | act_1 | act_2 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0.077 | 0.141 | 0.208 | 248 | 85 | 77 | 19 | 12 | 16 |
| 1 | 0.086 | 0.116 | 0.180 | 373 | 121 | 122 | 32 | 14 | 22 |
| 2 | 0.087 | 0.111 | 0.160 | 495 | 171 | 169 | 43 | 19 | 27 |

| t | total customers | total purchases | total_rate | opt_impressions_rate | regret_rate | regret |
|---|---|---|---|---|---|---|
| 0 | 410 | 47 | 11.5% | 18.8% | 0.093 | 38.2 |
| 1 | 616 | 68 | 11.0% | 19.8% | 0.070 | 43.1 |
| 2 | 835 | 89 | 10.7% | 20.2% | 0.053 | 44.4 |

**Checking the math for day `t = 0`:**
- 410 customers: 248 + 85 + 77 = 410 (about 60% / 20% / 20%, as requested).
- Best observed arm = arm 2 (rate 0.208 = 16/77). So `max_rate = 0.208`, `opt_impressions = 77`.
- `total_rate` = 47 / 410 = 0.115
- `opt_impressions_rate` = 77 / 410 = 0.188
- `regret_rate` = 0.208 − 0.115 = 0.093
- `regret` = 0.093 × 410 ≈ 38.2 → "if everyone had gotten arm 2, we'd have about 38 more purchases."

**What this shows:**
- `opt_impressions_rate` stays stuck around 20%, because we locked the best arm at 20% of traffic.
- `regret` keeps growing.
- **This is the weakness of a fixed-split A/B test: it never learns.**

A good bandit strategy (ε-greedy, UCB, …) gradually shifts customers to the better arm, so `opt_impressions_rate` climbs toward 100% and `regret` grows more slowly.

### 🎯 One-line summary

**The env is a simulated shop. We send it `ps` (how to split customers), it runs the customers through the arms and reports the results back.** Our job in the TODOs is to write the "owner's brain" (`BanditAgent`) that reads the books and picks a smart `ps`.

---

## 7. Arm vs. Env vs. Agent

### 🎭 Three characters

| | In the shop story | Job | Smart? |
|---|---|---|---|
| **Arm** | **One recipe** | A customer tries it → ✅ or ❌ | ❌ just random, based on its secret |
| **Env** | **The shop** (door + staff + account book) | Lets customers in, sends them to recipes, keeps the books | ❌ only follows orders |
| **Agent** | **The owner** | Reads the books and **decides** today's split | ✅ **the only one that thinks** |

They are **nested**: the Env contains several Arms. The Agent sits outside and gives orders to the Env.

```
 Agent (owner)  ← the brain, must think
     │  orders ps = [0.6, 0.2, 0.2]
     ▼
 ┌──────── Env (shop) ─────────┐
 │  Arm 0    Arm 1    Arm 2    │  ← 3 recipes
 │  (10%)    (12%)    (13%)    │
 └─────────────────────────────┘
     │  returns the books [(6,1), (2,0), (2,1)]
     ▼
 Agent reads the books and thinks again...
```

### 🧠 What is the Agent?

**The Agent is the decision maker.** It has exactly one job:

> **take the books (`state`) in → give the split (`ps`) out**

```
  state                          ps
[(248,19), (85,12), (77,16)]  →  Agent  →  [0.1, 0.1, 0.8]
 "what happened so far"                     "how to split customers today"
```

In code, the agent is `BanditAgent`. **Each method is an owner with a different personality.** They all take `state` and return `ps`; only the way they think differs (see [section 8](#8-the-banditagent-policies-short-version)).

### 🔁 How the three work together

```python
env = MusketeerEnv(true_ps=[0.12, 0.13, 0.15, 0.16], avg_impressions=400)  # open the shop (builds 4 Arms inside)
agent = BanditAgent()                                                      # hire the owner

for t in range(250):                      # 250 days
    state = env.get_state()               # 1. shop gives the books to the owner
    ps = agent.eps_greedy(state, t)       # 2. owner thinks and decides ps
    env.step(ps)                          # 3. shop runs one day with ps (calls arm.pull() inside)
```

**Who calls whom:**
- **We** call the `agent` and the `env`.
- `env.step()` calls `arm.pull()` by itself.
- **The Agent and the Arms never talk directly.** The agent only sees the books.

### 🔑 Who knows what

| | Knows `true_p` (secret) | Knows the books (`state`) | Decides `ps` |
|---|---|---|---|
| Arm | ✅ (its own) | ✅ (its own) | ❌ |
| Env | ✅ | ✅ | ❌ |
| **Agent** | ❌ **no** | ✅ | ✅ |

This is why the problem is hard: **the only one who decides is the only one who doesn't know the secret.**

### 🧩 `__init__`, `self`, and does `BanditAgent` need counters?

- `__init__` runs **automatically** when an object is created. `Arm(0.1)` = "make an empty object, then call `__init__(self, 0.1)` on it". It sets up the object's starting data.
- `self` = **the object currently being talked about**. `a = Arm(0.1)` and `b = Arm(0.5)` use the same class, but `a.true_p` and `b.true_p` are separate.
- `pass` = "do nothing". `BanditAgent.__init__` is just `pass` because the agent doesn't need to remember anything: everything it needs arrives through its parameters (`state`, `t`).

| | Who keeps the counters? | Agent needs its own counters? |
|---|---|---|
| **HW13** | The Env (each `Arm` counts itself) and sends them in `state` | ❌ No — keep `__init__` as `pass` (two copies of the counters = two things to keep in sync) |
| **Contest** | Nobody — the server only returns 0/1 per pull | ✅ Yes — store `self.impressions`, `self.actions` in `__init__` |

### 🔗 HW13 vs. Contest

| | HW13 | Contest |
|---|---|---|
| Arm + Env | Classes on your computer | **The instructor's server** |
| `env.step(ps)` | A function call | A POST to `/update_state` |
| `env.get_state()` | Per-arm `(impressions, actions)` | Only a flat list of 0/1 rewards — **you** must remember which setting gave which reward |
| Agent | `BanditAgent` | **Your own code ← this is what gets scored** |

**Arm and Env are given. Your only job is to write the Agent** — in both HW13 and the contest.

---

## 8. The `BanditAgent` policies (short version)

> Full notes (code, examples, strengths/weaknesses, traps): **`BanditAgent_Policies.md`**

Every policy: **`state` in → `p_actions` out** (n numbers, sum = 1).

| TODO | Policy | Idea in one line | Learns? | Knobs |
|:---:|---|---|---|---|
| — | `equal_weights` | Same share for every arm, forever | ❌ | — |
| 1 | `randomize` | Random weights ÷ their sum | ❌ | — |
| 2 | `eps_greedy` | ε spread evenly (explore), 1 − ε to the best observed arm (exploit); ε shrinks over time | ✅ | ε, γ |
| 3 | `softmax` | P(arm i) ∝ exp(rate_i / τ); small τ = greedy, big τ = explore; τ shrinks over time | ✅ | τ, γ |
| 4 | `ucb` | 100% to argmax(rate + √(2 ln N / n_i)); rarely tried arms get a bonus | ✅ | — |
| bonus | Thompson Sampling | Sample a plausible rate for each arm from a Beta distribution; share = how often each arm wins | ✅ | — |

**Two shared helpers** make all of them short:
- `_counts(state)` → numpy arrays `impressions`, `actions`
- `_rates(state)` → observed rate per arm (0 if never pulled)

**Explore vs. exploit, per policy:**
```
pure explore ◄──────────────────────────────────────────► pure exploit
randomize   equal_weights      ucb      softmax   eps_greedy   (always best)
(no learning)                  └──── learns, shifts right over time ────┘
```

---

## 9. Simulation results & how to read them

### What the cells under "Simulation Results" do

| Cell | What it does |
|---|---|
| **1. Sanity check** | Runs 20 steps with `equal_weights` so every arm has data, then asks **all 5 policies** what split they'd use for the **same** state. Just checks each returns an array that sums to 1. |
| **2. The race** 🏁 | Builds **5 identical envs** (one per policy, so each agent sees the results of its *own* decisions), runs **250 steps**, then stacks each env's `show_df()` into one table `df` with a `policy` column. |
| **3. `melt`** | Reshapes `df` from **wide** (one column per metric) to **long** (`policy, t, variable, value`), the format `plotnine` wants. |
| **4. Plot** | One line per policy (`color='policy'`), x = step, one small chart per metric (`facet_wrap('~variable')`), each with its own y-scale (`scales='free_y'`, because regret is in the thousands and rates are ~0.15). |

**Reading the `melt` output**, e.g. `ucb  249  total_rate  0.150465` = "for the UCB shop, at step 249, the cumulative conversion rate is 15.05%". It barely changes between steps 245–249 because it's cumulative over ~100,000 customers; 400 more customers hardly move it.

### Output of the sanity-check cell (same state, t = 19)

| Agent | `p_actions` | Meaning |
|---|---|---|
| equal_weights | `[0.25, 0.25, 0.25, 0.25]` | Even split, ignores the state |
| randomize | e.g. `[0.16, 0.18, 0.32, 0.34]` | Random; changes every run |
| eps_greedy | `[0.06, 0.06, 0.06, 0.81]` | ε = 0.3·0.99¹⁹ = 0.248 → each arm gets 0.248/4 = 0.062, best arm gets +0.752 = 0.814 |
| softmax | e.g. `[0.03, 0.05, 0.35, 0.57]` | τ = 0.1·0.9¹⁹ ≈ 0.0135. Best arm gets most, the close 2nd (15%) also gets a lot |
| ucb | `[0, 0, 0, 1]` | 100% to one arm |

Same data, different decisions. The last three all point at arm 3 (the true best), with different confidence: ucb (100%) > eps_greedy (81%) > softmax (57%).

### Results table (average of 20 runs, at t = 249)

Setup: 4 arms with true rates **[12%, 13%, 15%, 16%]**, ~400 customers per step × 250 steps ≈ **100,000 customers** in total.

| Policy | `total_rate` | `opt_impressions_rate` | `regret_rate` | `regret` |
|---|---|---|---|---|
| equal_weights | 14.01% | 25.0% | 0.0200 | 1992 |
| randomize | 14.02% | 25.1% | 0.0202 | 2017 |
| eps_greedy | 15.67% | 85.9% | 0.0028 | 277 |
| **softmax** | **15.82%** | **93.0%** | **0.0012** | **123** |
| ucb | 15.18% | 57.5% | 0.0079 | 790 |

**All values are at the last step (t = 249) and cumulative from the first step.**

Reference points: the best possible `total_rate` is **16%** (always arm 3); an even split gives the average **(12+13+15+16)/4 = 14%**.

### How to read each column

#### 1. `total_rate` — what % of customers bought ⬆️ higher is better
$$\text{total\_rate} = \frac{\text{all purchases}}{\text{all customers}}$$
- softmax **15.82%** → out of ~100,000 customers, about **15,820** bought.
- equal_weights **14.01%** → about **14,010** bought.
- **Ceiling = 16%**. Softmax is almost there.

#### 2. `opt_impressions_rate` — what % of customers went to the best arm ⬆️ higher is better
$$\text{opt\_impressions\_rate} = \frac{\text{customers sent to the best arm}}{\text{all customers}}$$
- softmax **93%** → 93 of every 100 customers went to the best arm.
- equal_weights **25%** → 4 arms split evenly, so the best arm only gets 1/4.
- ucb **57.5%** → still spends a lot of customers trying other arms.

Tells you **how fast the agent found the best arm and how confidently it committed to it.**

#### 3. `regret_rate` — conversion rate lost ⬇️ lower is better
$$\text{regret\_rate} = \text{rate of the best arm} - \text{total\_rate}$$
"How much higher would our rate be if we had always used the best arm?"
- equal_weights **0.0200** → 16% − 14% = lost **2 percentage points**.
- softmax **0.0012** → lost only **0.12 percentage points**.

#### 4. `regret` — number of purchases lost ⬇️ lower is better (the most important one)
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

> ⚠️ In the code, "best arm" means the highest **observed** rate, not the highest `true_p`. So the numbers may differ slightly from hand calculations with 16%, but they're fine for comparing policies.

> ℹ️ Rerunning the plot cells gives slightly different numbers (one random run instead of an average of 20), but the ranking should stay the same.

### 🏆 Conclusion (TODO 5)
- **`softmax`** is best: lowest regret in **all 20 runs**, ~93% of traffic to the best arm. Caveat: in **1 of 20** runs it locked onto the wrong arm (τ decays fast → may commit too early); its worst run (15.00%) was below ε-greedy's worst (15.45%).
- **`eps_greedy`** is a close second: learns, but explores blindly (worst arm gets the same exploration share as the 2nd-best).
- **`ucb`** learns but slower: cautious bonus + deterministic, a whole batch (~400) goes to one arm per step.
- **`equal_weights` / `randomize`** are worst (~14%): they never use the state, so they never learn — like a classic A/B test during its test period.
- The ranking depends on the parameters (ε, τ, γ) and the true rates; tune for your specific problem.

---

## 10. Contest game plan

### How the contest differs from HW13

| | HW13 | Contest |
|---|---|---|
| Number of arms | 4 | **64** (2⁶ switch combinations) |
| Traffic | ~400 per step, many steps | **1 reward per pull**, 1000 pulls per round |
| Who keeps counts | The env | **You** |
| Mistakes | Free, rerun anytime | **Cost real pulls**, can't undo |
| Score | `regret` etc. | Sum of rewards in pulls **51–1000** and **1051–2000** |

### The key problem: 64 arms, 50 free pulls
You can't even try every combination once in the free pulls. Two ways to think about it:

1. **Treat each combination as an arm (64 arms).** Simple, but each arm gets only ~15 pulls on average out of 1000 → very noisy estimates.
2. **Model each switch separately.** Estimate "does switch k ON help or hurt?" using *all* pulls where switch k was ON vs. OFF. Every pull gives information about all 6 switches at once, so you learn ~6× faster. Works well **if** switch effects are roughly independent (additive). If switches interact (e.g. 2 and 5 only help together), this can miss the best combo.

A practical mix: use the per-switch view to narrow down to a few promising combinations, then run a bandit over those.

**Which algorithm?** Tested on 4 kinds of 64-combo fake servers (100 runs each): **ε-greedy** was best or tied every time and had the safest worst case; softmax was close; Thompson Sampling (flat prior) was clearly worse because it explores too much with 64 combos and only 950 scored pulls.

### Suggested workflow
1. **Build a local fake server first**: 64 random probabilities, same `pull(arms) → 0/1` interface. Test your strategy there many times (different seeds) before touching the real server.
2. **Write your own logger** — the server's `get_state` returns only a flat `reward_list`, not which switches you used. Keep a list of `(pull_number, arms, reward)` and **save it to a file** (CSV/JSON) after every request, in case the notebook crashes.
3. **Use pulls 1–50 for exploration** (they're free): spread them over many different combinations.
4. **Pulls 51–1000**: exploit more and more, keep a little exploration.
5. **Round boundary**: probabilities are reshuffled **after pull 1000**. Make sure no request crosses it (e.g. if `count = 995`, ask for `times = 5`, not 10). Then **reset your counters** for round 2 — round-1 data is useless.
6. **Batch size (`times`)**: `times = 1` = most adaptive (decide after every pull) but most requests. Larger batches = fewer requests but less adaptive. Small batches (1–10) are a good compromise.

### API reminders
- `POST {url}/update_state` with `json={"times": n, "arms": [1, 3, 5]}` and `headers={"Authorization": token}` → returns `limit_reach`, `request_reward` (list of 0/1).
- `GET {url}/get_state` with the same header → `count`, `cumulative_reward`, `reward_list`. **Free** to call; use it to check your pull count.
- `arms` = which switches are **ON** (numbers 1–6); the rest are OFF. Check whether an empty list `[]` (all OFF) is accepted before relying on it.
- Token = two 5-digit scores concatenated, **as a string**, zero-padded (`'01234' + '56789'`).
- ⚠️ **Never "Run All"** on the contest notebook: the example cells spend real pulls.

---

## 11. Python / NumPy cheat sheet for this code

| Code | What it does | Example |
|---|---|---|
| `np.random.random()` | One random float in `[0, 1)` | `0.7302…` |
| `np.random.random(n)` | Array of n random floats | `[0.2, 0.5, 0.3, 0.8]` |
| `np.random.choice(a=3, size=5, p=[.6,.2,.2])` | Pick 5 numbers from `0,1,2` with given probabilities (`p` **must sum to 1**; `p=None` = uniform) | `[0, 0, 2, 0, 1]` |
| `np.random.triangular(lo, mode, hi)` | Random number between lo and hi, most likely near mode | `412.7` |
| `np.random.beta(a, b)` | Random rate in `[0, 1]` from a Beta distribution (used in Thompson Sampling) | `0.153` |
| `np.argmax(x)` | **Index** of the largest value | `np.argmax([.1,.3,.2])` → `1` |
| `np.argmin(x)` | Index of the smallest value | |
| `np.full(n, v)` | Array of n copies of v | `np.full(4, .06)` → `[.06,.06,.06,.06]` |
| `np.zeros(n)` | Array of n zeros | |
| `np.divide(a, b, out=..., where=b>0)` | Divide, but only where `b > 0` (avoids division by zero) | |
| `x / x.sum()` | **Normalize**: make values sum to 1 | `[2, 6] / 8` → `[.25, .75]` |
| `[f(x) for x in xs]` | List comprehension: build a list in one line | `[Arm(p) for p in true_ps]` |
| `f'rate_{i}'` | f-string: put a variable inside a string | `i=2` → `'rate_2'` |
| `a, b = (1, 2)` | Tuple unpacking | `imp, act = arm.get_state()` |
| `pd.DataFrame(list_of_dicts)` | Each dict → one row | |
| `pd.concat([df1, df2])` | Stack tables on top of each other | |
| `df.melt(id_vars=[...])` | Wide table → long table (for plotting) | |

---

## 12. Common pitfalls (things that actually went wrong)

| Pitfall | Symptom | Fix |
|---|---|---|
| **`return` ended up in the wrong method** after pasting helpers into the middle of `equal_weights` | `equal_weights` returned `None`. It *still ran* because `np.random.choice(p=None)` means uniform — so the bug was silent | Keep each `return` directly under its own method; check that every policy's output is an array summing to 1 |
| **`p_actions` doesn't sum to 1** | `ValueError: probabilities do not sum to 1` from `np.random.choice` | Always normalize: `p / p.sum()` |
| **Softmax overflow** with tiny τ | `exp(1600)` = `inf` → `nan` probabilities | Subtract the max first: `np.exp((rates - rates.max()) / tau)` |
| **UCB division by zero / `log(0)`** | `inf` or `nan` scores | Try never-pulled arms first; use **total pulls** (not step `t`) inside the log |
| **Confusing observed rate with true rate** | "Arm A got 14/100, so it's better than B's 9/100" | With few pulls, rates are noisy. Keep exploring until you have enough data |
| **Judging from one run** | Different ranking each time you rerun | Average over several seeds |
| **Running contest example cells** | Wasted real pulls | Never Run All; build a local simulator first |
| **Editing the notebook while it's open** | VS Code shows old content / asks which version to keep | Close and reopen the file after outside edits |

---

## 13. Glossary

| Term | Meaning |
|---|---|
| **Arm** | One option you can choose (slot machine / page version / switch combination) |
| **Pull** | Choosing an arm once and getting a reward |
| **Reward** | The result of a pull: 1 (✅ success) or 0 (❌) |
| **Impression** | One customer seeing a page version = one pull |
| **Action / Conversion** | The customer did the thing we want (click, buy) = reward 1 |
| **Conversion rate** | actions ÷ impressions |
| **`true_p`** | The real (hidden) success probability of an arm |
| **Observed rate** | Our estimate of `true_p` from the data so far (`get_rate()`) |
| **Bernoulli trial** | A random experiment with outcome 1 (prob p) or 0 (prob 1 − p) — exactly what `pull()` does |
| **Explore** | Try arms we're unsure about to learn more |
| **Exploit** | Use the arm that looks best right now |
| **Greedy** | Always exploit (pick the current best) |
| **Policy** | A rule for choosing arms (= the agent's strategy) |
| **Agent** | The decision maker that runs a policy |
| **Environment (Env)** | The world the agent acts in; returns rewards |
| **State** | What the agent can see: `(impressions, actions)` for each arm |
| **ε (epsilon)** | Share of traffic used for random exploration in ε-greedy |
| **τ (tau), temperature** | Softmax knob: high = spread out, low = greedy |
| **γ (gamma), decay** | Multiplier that shrinks ε or τ each step |
| **Regret** | Rewards lost compared to always using the best arm |
| **Time step `t`** | One round (one "day") in the simulation |
| **A/B test** | Fixed traffic split during a test period, then pick the winner — what `equal_weights` imitates |
| **Thompson Sampling** | Bayesian policy: sample a plausible rate per arm, pick the highest |
| **Beta distribution** | A distribution over rates in [0, 1]; `Beta(1+successes, 1+failures)` describes what we believe about an arm's rate |
