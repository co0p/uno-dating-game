# Game logic

The design behind the rules, and the numbers behind the design.

[How to actually play the game → README](README.md)

Everything here was measured with the simulator in `uno_dating_game.py` over thousands of
simulated dates per scenario, not guessed. Reproduce any figure with:

```bash
python3 uno_dating_game.py sim --target 20
python3 uno_dating_game.py sim --stacks 2 --target 30
```

Unless stated otherwise, a "typical pair" answers ~90% of the questions and elaborates on ~60%
of the +2/+4 cards, and players hold on to their wilds unless they have to.

---

# 1. The rules as they now stand

| | |
| --- | --- |
| **Setup** | 12 cards each: 1 WILD + 1 WILD DRAW FOUR (the same two in every hand) + 10 random coloured. The rest of the deck is the stack, face down. |
| **Draw** | On your turn you draw the top card of the stack. It is the prompt. |
| **Match** | You must play a card from your hand with the same colour, or the same number. A wild matches anything. |
| **Split** | Match by colour -> the prompt sets the theme, your card sets the intensity. Match by number -> the prompt sets the intensity, your card sets the theme. Matching both ways is your choice. |
| **Effect** | The card you play carries the effect (+2, +4, REVERSE, SKIP, WILD). |
| **No match** | Nothing is played, no question is asked, and the other player draws next. If they have run out of cards, the date is over. |
| **No draw** | Nobody draws a replacement. Your hand shrinks by one only when you actually play a card. |
| **Ending** | Quick date: both hands empty. Long date: 30 points, or both hands empty. |

Three of those rules exist because of a measurement or a contradiction, and they are explained
below.

---

# 2. The prompt comes from the stack, and your hand pays for it

This is the core of the game now. You draw a card from the stack - that is the prompt - and then
you have to find a card in your hand that matches it. The card you play decides the effect, and
the way it matches decides how the question is assembled.

**Why the prompt comes from the stack.** It keeps the deck in charge of the content. Every date
is a sequence of subjects and depths that the players did not choose, which is the entire point
of a dating game built on cards: it asks the question you would not have thought of asking.

**Why the split rule.** The prompt carries both a colour and a number, and your hand card
carries both too. Rather than throwing half of that information away, the match decides which
half is used:

- match by **colour** -> the prompt sets the theme, your card sets the intensity
- match by **number** -> the prompt sets the intensity, your card sets the theme

So a player who wants to steer the *subject* matches by colour and accepts whatever depth their
own card brings; a player who wants to steer the *depth* matches by number and accepts whatever
subject their card brings. When a card matches both ways, that choice is explicit.

**Why the effect comes from the card you play.** The card you play is the one you are spending,
and in UNO the special card is always the one that does something. It also keeps the two halves
of a turn separate: the stack says what to talk about, your hand says how to talk about it.

### The cost of the matching rule

Requiring a match costs roughly a third of the turns. A hand of ten coloured cards holds about
two of each colour and one of most numbers, so a random prompt has a good chance of matching
nothing:

| quick date | |
| --- | --- |
| questions asked | 21.4 |
| prompts nobody could match | 5.4 (one in five turns) |
| special cards played | 8.3 |
| theme share across all dates | 25% each |
| biggest single theme in one date | 34% |
| longest run of one theme | 3.0 questions |

That is a real cost, and the wilds are what pay for it: a wild matches anything, so it is the
answer to every stuck moment. Saving them is the central tactic of the game, and once they are
gone the deck starts passing prompts around. A player who spends both wilds early will find
themselves passing the turn far more often.

The theme balance is much better than it was with the old "match the discard pile" rule, where
one theme took 36% of a date with runs of 5.8 questions. Now the prompts come from the stack
rather than from the chain of cards, so the subjects mix instead of arriving in blocks.

---

# 3. There is no replacement draw

The original rules said two things that cannot both be true:

> *"The played card goes onto the discard pile, and Player A draws a replacement card."* (rules)
> *"Quick date: Play until both players have used their 12 starting cards."* (rules)

With a replacement draw, your hand never empties, so "until you have used your 12 starting
cards" can never end. We picked one side: **no replacement draw**. You play a card, it goes on
the discard pile, and your hand shrinks by one.

### What you gain

- **A real ending.** The date ends when the hands are empty. No arbitrary turn limit, no
  reshuffle rule, no asking question 90.
- **Every card is a choice.** You pick which of your 12 cards to spend, so you can build an arc on
  purpose. With a replacement draw, your hand is refilled with random cards and the choice gets
  diluted.
- **Faster turns.** ~90 seconds per question instead of two minutes, because there is no
  deliberation about what to draw.
- **A stable score curve.** Roughly 1.1 points per question, so the milestones in the ladder line
  up with the arc of the date.

### What you lose

- **Only 24 of 108 cards are used per quick date.** The coloured cards get rarer: **17% of quick
  dates contain no 9 at all**, so the bold & vulnerable question never shows up.
- **A lower ceiling.** ~24 points at typical engagement, ~28 if nobody ever declines. That is why
  the quick date target is 20 and not 30.
- **Less UNO tension.** Holding your last card stops being a moment, and there is no reshuffle
  panic. Counter: your final card is your choice, so make it count.
- **A lopsided hand is possible.** Eight blue cards means eight friendship questions. You cannot
  reshuffle that away - but you can swap hands before you start, which is a decent excuse to look
  at the deck together.

**The middle ground we chose:** no replacement draw, but a second hand of twelve when yours runs
out. That keeps the crisp ending of the quick date and still allows a longer one.

---

# 4. The black cards are fixed

Every hand contains **one WILD and one WILD DRAW FOUR**; the other ten cards are random. The same
two black cards, in every hand, for both players.

**Why.** The black cards are the depth tools of the game *and* the safety net that makes the
matching rule survivable. A WILD changes the theme, a +4 asks the deepest question in the deck
("tell me everything"), and both match any prompt. If they are random, a third of all dates
never reach the +4 at all:

| quick date | fully random hand | fixed black cards |
| --- | --- | --- |
| dates with no +4 played | 36.6% | **0%** |
| average points | 22.7 | **23.9** |
| prompts nobody could match | 6.1 | 5.4 |

Both players hold the same tools, so nobody is holding the better hand, and 10 of 12 cards stay
pure uncertainty.

**The cost.** The hand has less texture: no "lucky hand with three wilds", no "bad hand with
none". The +4 becomes reliable rather than an event, and reliable things turn into routine if you
let them - so the README tells you to spend it late, not on turn 3.

**What is still random:** themes, intensity, and the occasional SKIP, REVERSE or +2.

---

# 5. The score, and where the targets come from

Points are shared, never individual. A card is worth 1 point if it gets answered, plus bonuses:
+2 adds 1 if they elaborate, +4 adds 2, REVERSE gives 1 per answer.

### Quick date - 12 cards each

21.4 questions asked, 5.4 prompts nobody could match, 8.3 special cards played.

| | points |
| --- | --- |
| guarded pair (80% answer / 50% elaborate) | 21.2 |
| typical pair (90% / 60%) | **23.9** |
| nobody ever declines (100% / 100%) | 28.2 |

| target | reached | at question |
| --- | --- | --- |
| 15 points | 100% | 14 |
| **20 points - Growing Closer** | **94%** | 18 |
| 22 points | 81% | 19 |
| 25 points - Deep Connection | 42% | 21 |
| 30 points | 2% | 23 |

**Target: 20 points.** It is reached by almost every pair with room to spare, and 25 becomes the
marker of a night that went deeper than usual.

### Long date - 24 cards each (a second hand)

43.3 questions asked, 48.4 points on average, 13.8 unmatched prompts.

| target | reached | at question |
| --- | --- | --- |
| **30 points - Unforgettable Connection** | **100%** | 27 |
| 35 points | 99.7% | 32 |
| 40 points | 97.7% | 36 |
| 45 points | 85% | 40 |

**Target: 30 points.** It is reached every time, around question 27, which leaves the second hand
as headroom rather than as a requirement.

---

# 6. Deck math

| | |
| --- | --- |
| standard deck | 108 cards = 100 coloured + 8 black (4 WILD + 4 WILD DRAW FOUR) |
| one hand | 2 black + 10 coloured |
| quick date | 2 hands dealt = 4 black + 20 coloured; the stack holds 80 coloured + 4 black |
| long date | 4 hands dealt = all 8 black + 40 coloured; the stack holds 60 coloured |
| prompts drawn | ~27 in a quick date, ~57 in a long date - the stack always covers it |
| jokers (112-card version) | 4 extra cards with no assigned meaning - treat them as +4, or use the 108-card deck |

The long date uses all eight black cards exactly: four hands of two. A third hand each is still
possible: the black cards are identical, so they simply get reused.

---

# 7. The rules the original card left open

The original ruleset has gaps. These are the calls we made and why.

| Gap | Call | Why |
| --- | --- | --- |
| "Draw Two" and "Wild Draw Four" | They do not draw cards. They become conversation modifiers: +2 = "tell me more", +4 = "tell me everything". | Drawing 2 and 4 cards would bury a date game in paperwork. The visual identity stays, the mechanic changes. |
| Special cards have no number | When you play one, the depth of the question comes from the prompt you matched. The +4 is always intensity 9. | Without a rule the asker invents one every time, which slows the game down and makes scores incomparable. |
| REVERSE | Both players answer the same question, 1 point per answer (2 if you both answer). | In UNO, reverse changes direction, which does nothing for two players. The card gets the only meaning that matters here. |
| SKIP | Either skip the question, or hand it to your partner to ask instead. No points either way, and you still lose the card. | The original wording is "skip the current question or invite your partner to ask a different question" - both are implemented so a SKIP is never wasted. |
| WILD | You choose the theme; the depth comes from the prompt. | The WILD is "ask about something else", and it is also the only card that matches any prompt. |
| What the prompt contributes | The prompt and your hand card split the theme and the intensity, decided by how you match. | The prompt carries both a colour and a number. Using only one of them wastes half the information and leaves the player with no say in the question. |
| What happens if nothing matches | Nothing is played, no question is asked, and the other player draws next. | This is the rule that makes a hand matter: your hand is what lets you ask. |
| When the date ends with a player unable to match | If the other player has run out of cards, the date is over. | Otherwise the last player would keep drawing prompts they cannot use, forever. |
| Deck exhaustion | Reshuffle the discard pile back into the stack. | Should not trigger with 2 hands each, but the rule exists so nobody is stuck mid-date. |
| "UNO" call | Optional, when you play your second-to-last card. | A nice way to signal that the date is nearly over. |
| Declining a question | Always allowed, always worth 0 points, never awkward. | Some questions are too early, too private or just wrong for tonight. The score is shared, so skipping costs nobody individually. |

---

# 8. The question bank

The rules assume players invent questions on the fly. They do not, especially in the 7-9 range,
so `questions.py` ships a bank: 80 questions (4 themes x 10 intensities, 2 each), plus follow-up
lines for +2 and +4 and a deeper layer for elaborations.

**80 is nearly enough now, but it will not stay that way.** The same (theme, intensity) slot comes
up 3 or more times in **29% of quick dates** (3 times in 27%, 4 times in 2%). With the old rules
that figure was 65%, because every question came from a single chain of cards; now the prompts
mix, so the same slot repeats much less. Three questions per slot (120 in total) would make
repetition a non-issue.

---

# 9. Tooling

| file | what it does |
| --- | --- |
| `uno_dating_game.py` | Rules engine, deck, deal, matching, scoring, and the balance simulator (`sim` subcommand) |
| `questions.py` | The question bank, answers and follow-ups |
| `demo.py` | Two virtual people (Ana: warm, answers almost everything; Marco: reserved, declines sometimes) playing a full date, with a transcript |
| `make_cards.py` | Generates the logo and the UNO-style card art in `cards/` |

```bash
python3 demo.py --seed 3 --compact                   # a quick date, one line per turn
python3 demo.py --seed 3 --compact --stacks 2        # the long date
python3 uno_dating_game.py deal --seed 5              # deal and inspect a hand
python3 uno_dating_game.py sim --target 20
```

---

# 10. Open questions

- **Should the wilds be matchable against a wild prompt?** Right now a drawn wild constrains
  nothing, so any card in your hand matches it. It is the one place where the rule is generous.
- **Should a 9 be guaranteed?** 17% of quick dates never reach a bold & vulnerable question.
  Fixing a third card per hand would solve it, at the cost of one more card of randomness lost.
- **Is 20 the right quick date target?** It is reached 94% of the time, which is close to a
  formality. 25 would be a real goal that most dates miss.
- **Should the prompt be visible to both players?** It is revealed to both, which means the
  partner can see which card you matched and which half of the question you took from the stack.
- **Should the SKIP still cost a card?** It is the only card that produces no question. It is also
  the only card that can hand the conversation to the other person.
- **How does a hand end?** Playing your last card could be a moment - a saved question for the
  end - but the rules currently treat it like any other turn.
