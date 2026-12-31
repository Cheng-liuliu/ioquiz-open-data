# ioquiz open data: free personality test and quiz questions

Every question behind the 95 free questionnaires and quizzes on [ioquiz.com](https://ioquiz.com): **3,018 questions** with answer options, scoring keys (dimensions and reverse-keyed items), correct answers and explanations for knowledge quizzes, and the source of each item.

**Want to take the tests instead of reading them?** Every test in this repository runs free on [ioquiz.com](https://ioquiz.com/tests), with instant results, no sign-up and no email. Each row below links to its online version.

## What is inside

| File | What it holds |
| --- | --- |
| [`tests/<slug>.json`](tests) | One file per test: title, link to the online test, license, item source, scoring key and every question |
| [`index.json`](index.json) | A list of all tests with question counts, formats and licenses |
| [`all-questions.csv`](all-questions.csv) | All 3,018 questions in one flat table, for spreadsheets and quick analysis |

Only the questions are published here. Result descriptions, articles and artwork stay on [ioquiz.com](https://ioquiz.com). The brain games on the site generate their puzzles in code, so they have no fixed question list and are not included; you can [play them on ioquiz.com](https://ioquiz.com/categories/brain-games).

## Data format

A shortened example from `tests/big-five-personality.json`:

```json
{
  "slug": "big-five-personality",
  "title": "Big Five Personality Test",
  "url": "https://ioquiz.com/tests/big-five-personality",
  "license": { "id": "Public-Domain", "name": "Public domain (International Personality Item Pool)" },
  "scoring": {
    "kind": "likert_dimensions",
    "min": 1,
    "max": 5,
    "scaleLabels": ["Very inaccurate", "Moderately inaccurate", "Neither accurate nor inaccurate", "Moderately accurate", "Very accurate"],
    "dimensions": [{ "id": "openness", "label": "Openness to experience" }]
  },
  "questions": [
    { "id": "o1", "type": "likert", "dimension": "openness", "reverse": false, "prompt": "I have a rich vocabulary." }
  ]
}
```

### How each format is scored

| `scoring.kind` | How to score it |
| --- | --- |
| `likert_dimensions` | Each statement is rated on the scale. Reverse-keyed items are flipped (max + min - answer). Each dimension score is the mean of its items, rescaled to 0-100. |
| `likert_total` | Each statement is rated on the scale, reverse-keyed items are flipped, and all items are averaged into one 0-100 score. |
| `likert_axes` | Each statement belongs to one axis. Reverse-keyed items are flipped. Each axis score is the mean of its items, rescaled to 0-100 between its two ends. |
| `choice_dimensions` | Each option belongs to one dimension and may carry a weight (default 1). A dimension's score is the points it received out of the most it could have received (in each question, the largest weight among its options), as 0-100. Paired items (pair: true) have four options: clearly A (weight 2), slightly A (1), slightly B (1), clearly B (2). The highest dimension is the result; with tieBreak head_to_head, ties are settled by the items where the tied dimensions met. |
| `sum_choices` | Each option has a point value. The score is the sum of the chosen options; a few tests then map the total onto their own scale (for example an age). |
| `correct_answers` | One option per question is correct (correct: true). The score is the number answered correctly. |

The cut-offs we use to turn scores into results, and the result write-ups themselves, are part of the online tests on [ioquiz.com](https://ioquiz.com).

## License and attribution

Unless a test says otherwise, the questions are original ioquiz content licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You can copy, adapt and use them, including commercially, as long as you credit us:

> Questions from [ioquiz](https://ioquiz.com) (ioquiz-open-data), licensed under CC BY 4.0.

Please include the link to https://ioquiz.com. Each test file states its own license in `license`:

| License id | Meaning |
| --- | --- |
| `CC-BY-4.0` | Original ioquiz questions. Credit ioquiz with a link. |
| `Public-Domain` | Items from the [International Personality Item Pool](https://ipip.ori.org/). Free to use; please cite the IPIP. |
| `CC-BY-4.0 + Public-Domain` | Mix of original items and IPIP items. Items with an IPIP `source` are public domain; the rest are CC BY 4.0. |
| `CC-BY-4.0 + US-Gov` | U.S. citizenship civics questions are a U.S. government work; our answer options and explanations are CC BY 4.0. |
| `Pfizer-free-use` | PHQ-9 and GAD-7, copyright Pfizer Inc., which allows use without permission. Not covered by our CC BY license; cite the original authors. |

## A note on health questionnaires

The mental health tests are screening and self-reflection tools, not diagnoses. If you build something with them, say so to your users and point people who need help to a professional.

## All tests

### Career & Work

| Test | Questions | Format | License | Take it online |
| --- | ---: | --- | --- | --- |
| [Am I a Good Boss? Quiz](tests/am-i-a-good-boss.json) | 36 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/am-i-a-good-boss) |
| [Could You Be a CEO?](tests/could-you-be-a-ceo.json) | 40 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/could-you-be-a-ceo) |
| [Does My Boss Like Me Quiz](tests/does-my-boss-like-me-quiz.json) | 24 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/does-my-boss-like-me-quiz) |
| [Holland Code Career Test](tests/holland-code-career-test.json) | 40 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/holland-code-career-test) |
| [Leader or Follower Quiz](tests/born-to-lead-or-follow.json) | 36 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/born-to-lead-or-follow) |
| [Leadership Quiz](tests/successful-leader.json) | 36 | Rating scale, two-ended axes | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/successful-leader) |
| [Social Intelligence Test](tests/social-intelligence.json) | 28 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/social-intelligence) |
| [What Is Stopping Me from Success?](tests/what-is-stopping-me-from-success.json) | 18 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/what-is-stopping-me-from-success) |
| [What Type of Genius Are You?](tests/genius-type-quiz.json) | 36 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/genius-type-quiz) |
| [Will AI Replace My Job?](tests/will-ai-replace-my-job.json) | 20 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/will-ai-replace-my-job) |

### Fun Quizzes

| Test | Questions | Format | License | Take it online |
| --- | ---: | --- | --- | --- |
| [Animal Personality Quiz](tests/animal-personality-quiz.json) | 40 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/animal-personality-quiz) |
| [Archetype Quiz](tests/archetype-quiz.json) | 40 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/archetype-quiz) |
| [Are You the Main Character or an NPC?](tests/main-character-or-npc-quiz.json) | 16 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/main-character-or-npc-quiz) |
| [Cat Personality Quiz](tests/cat-personality-quiz.json) | 30 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/cat-personality-quiz) |
| [Does My Cat Love Me Quiz](tests/does-my-cat-love-me-quiz.json) | 24 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/does-my-cat-love-me-quiz) |
| [Does My Dog Love Me Quiz](tests/does-my-dog-love-me-quiz.json) | 24 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/does-my-dog-love-me-quiz) |
| [Dog Personality Quiz](tests/dog-personality-quiz.json) | 30 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/dog-personality-quiz) |
| [Feminine Archetype Quiz](tests/feminine-archetype-quiz.json) | 42 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/feminine-archetype-quiz) |
| [How Long Would You Survive Without Your Phone?](tests/how-long-would-you-survive-without-your-phone.json) | 36 | Multiple choice, points | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/how-long-would-you-survive-without-your-phone) |
| [Masculine Archetype Quiz](tests/masculine-archetype-quiz.json) | 32 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/masculine-archetype-quiz) |
| [Mental Age Test](tests/mental-age.json) | 36 | Multiple choice, points | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/mental-age) |
| [Minimalist or Maximalist Quiz](tests/minimalist-maximalist.json) | 36 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/minimalist-maximalist) |
| [Purity Test](tests/purity-test.json) | 100 | Multiple choice, points | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/purity-test) |
| [Travel Personality Quiz](tests/travel-personality.json) | 36 | Multiple choice, points | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/travel-personality) |
| [What Chapter of Life Am I In?](tests/what-chapter-of-life-am-i-in.json) | 16 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/what-chapter-of-life-am-i-in) |
| [What Kind of Life Will I Have?](tests/life-destiny-quiz.json) | 14 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/life-destiny-quiz) |
| [What Will Your 2027 Look Like?](tests/what-will-your-year-look-like.json) | 12 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/what-will-your-year-look-like) |
| [What Will Your Life Look Like at 40?](tests/life-at-40-quiz.json) | 14 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/life-at-40-quiz) |
| [Which Decade Do I Belong In?](tests/which-decade-do-i-belong-in.json) | 36 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/which-decade-do-i-belong-in) |
| [Which Tarot Card Are You?](tests/which-tarot-card-are-you.json) | 22 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/which-tarot-card-are-you) |
| [Who Are You in a Parallel Universe?](tests/who-are-you-in-a-parallel-universe.json) | 12 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/who-are-you-in-a-parallel-universe) |
| [Who Were You in a Past Life?](tests/who-were-you-in-a-past-life.json) | 16 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/who-were-you-in-a-past-life) |

### IQ & Knowledge

| Test | Questions | Format | License | Take it online |
| --- | ---: | --- | --- | --- |
| [General Knowledge Quiz](tests/general-knowledge.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/general-knowledge) |
| [History Quiz](tests/history-quiz.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/history-quiz) |
| [IQ Test](tests/iq-test.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/iq-test) |
| [Logic Test](tests/logic-test.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/logic-test) |
| [Mental Math Test](tests/mental-math.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/mental-math) |
| [Science Quiz](tests/science-quiz.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/science-quiz) |
| [US Citizenship Test Practice](tests/us-citizenship-test.json) | 120 | Knowledge quiz with answers | CC-BY-4.0 + US-Gov | [Take the free test](https://ioquiz.com/tests/us-citizenship-test) |
| [World Geography Quiz](tests/world-geography.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/world-geography) |

### Language & Words

| Test | Questions | Format | License | Take it online |
| --- | ---: | --- | --- | --- |
| [English Grammar Test](tests/english-grammar.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/english-grammar) |
| [English Idioms Test](tests/english-idioms.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/english-idioms) |
| [English Vocabulary Test](tests/english-vocabulary.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/english-vocabulary) |

### Love & Relationships

| Test | Questions | Format | License | Take it online |
| --- | ---: | --- | --- | --- |
| [Am I a Red Flag or a Green Flag?](tests/green-flag.json) | 36 | Rating scale, one score | CC-BY-4.0 + Public-Domain | [Take the free test](https://ioquiz.com/tests/green-flag) |
| [Attachment Style Test](tests/attachment-style.json) | 40 | Rating scale, several scores | CC-BY-4.0 + Public-Domain | [Take the free test](https://ioquiz.com/tests/attachment-style) |
| [Does My Partner Love Me Quiz](tests/does-my-partner-love-me-quiz.json) | 24 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/does-my-partner-love-me-quiz) |
| [How Many People Have a Crush on You?](tests/how-many-people-have-a-crush-on-you-quiz.json) | 14 | Multiple choice, points | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/how-many-people-have-a-crush-on-you-quiz) |
| [Is He a Red Flag?](tests/is-he-a-red-flag.json) | 28 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/is-he-a-red-flag) |
| [Is My Partner a Red Flag?](tests/is-my-partner-a-red-flag.json) | 28 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/is-my-partner-a-red-flag) |
| [Is She a Red Flag?](tests/is-she-a-red-flag.json) | 28 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/is-she-a-red-flag) |
| [Love Language Test](tests/love-language.json) | 50 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/love-language) |
| [Love Styles Test](tests/love-styles-test.json) | 15 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/love-styles-test) |
| [True Friendship Test](tests/true-friendship-test.json) | 24 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/true-friendship-test) |
| [What Kind of Friend Are You?](tests/friendship-style.json) | 36 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/friendship-style) |
| [What's Your Flirting Style?](tests/flirting-style-quiz.json) | 12 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/flirting-style-quiz) |
| [Why Am I Still Single? Quiz](tests/why-am-i-still-single-quiz.json) | 12 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/why-am-i-still-single-quiz) |

### Mental Health

| Test | Questions | Format | License | Take it online |
| --- | ---: | --- | --- | --- |
| [ADHD Test](tests/adhd-test.json) | 36 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/adhd-test) |
| [Anxiety Test (GAD-7)](tests/anxiety-test.json) | 7 | Multiple choice, points | Pfizer-free-use | [Take the free test](https://ioquiz.com/tests/anxiety-test) |
| [Burnout Test](tests/burnout-test.json) | 36 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/burnout-test) |
| [Chronotype Test](tests/chronotype-test.json) | 36 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/chronotype-test) |
| [Depression Test (PHQ-9)](tests/depression-test.json) | 9 | Multiple choice, points | Pfizer-free-use | [Take the free test](https://ioquiz.com/tests/depression-test) |
| [Executive Function Test](tests/executive-function-test.json) | 36 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/executive-function-test) |
| [Loneliness Test](tests/loneliness-test.json) | 20 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/loneliness-test) |
| [OCD Test](tests/ocd-test.json) | 24 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/ocd-test) |
| [Social Anxiety Test](tests/social-anxiety-test.json) | 20 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/social-anxiety-test) |
| [Stress Level Test](tests/stress-level-self-check.json) | 20 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/stress-level-self-check) |

### Money

| Test | Questions | Format | License | Take it online |
| --- | ---: | --- | --- | --- |
| [Financial Freedom Calculator](tests/financial-freedom-calculator.json) | 12 | Multiple choice, points | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/financial-freedom-calculator) |
| [Financial IQ Quiz](tests/financial-iq-quiz.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/financial-iq-quiz) |
| [Financial Literacy Quiz](tests/financial-literacy-quiz.json) | 36 | Knowledge quiz with answers | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/financial-literacy-quiz) |
| [How Rich Will I Be?](tests/how-rich-could-you-become.json) | 36 | Multiple choice, points | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/how-rich-could-you-become) |
| [Money Personality Test](tests/spending-personality.json) | 36 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/spending-personality) |

### Personality

| Test | Questions | Format | License | Take it online |
| --- | ---: | --- | --- | --- |
| [16-Type Personality Test](tests/16-type-personality-test.json) | 56 | Rating scale, two-ended axes | Public-Domain | [Take the free test](https://ioquiz.com/tests/16-type-personality-test) |
| [Am I Easily Manipulated?](tests/am-i-easily-manipulated.json) | 24 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/am-i-easily-manipulated) |
| [Big Five Personality Test](tests/big-five-personality.json) | 50 | Rating scale, several scores | Public-Domain | [Take the free test](https://ioquiz.com/tests/big-five-personality) |
| [Communication Style Test](tests/communication-style.json) | 36 | Rating scale, several scores | CC-BY-4.0 + Public-Domain | [Take the free test](https://ioquiz.com/tests/communication-style) |
| [Dark Triad Test](tests/dark-triad.json) | 36 | Rating scale, several scores | CC-BY-4.0 + Public-Domain | [Take the free test](https://ioquiz.com/tests/dark-triad) |
| [DISC Personality Test](tests/disc-personality-test.json) | 40 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/disc-personality-test) |
| [DnD Alignment Test](tests/dnd-alignment-test.json) | 18 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/dnd-alignment-test) |
| [Emotional Intelligence Test](tests/emotional-intelligence.json) | 48 | Rating scale, several scores | CC-BY-4.0 + Public-Domain | [Take the free test](https://ioquiz.com/tests/emotional-intelligence) |
| [Empathy Test](tests/empathy-test.json) | 36 | Rating scale, several scores | CC-BY-4.0 + Public-Domain | [Take the free test](https://ioquiz.com/tests/empathy-test) |
| [Enneagram Test](tests/enneagram-test.json) | 47 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/enneagram-test) |
| [Highly Sensitive Person Test (HSP Test)](tests/highly-sensitive-person-test.json) | 32 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/highly-sensitive-person-test) |
| [Introvert or Extrovert Test](tests/introvert-extrovert.json) | 36 | Rating scale, one score | CC-BY-4.0 + Public-Domain | [Take the free test](https://ioquiz.com/tests/introvert-extrovert) |
| [Left Brain Right Brain Test](tests/left-brain-right-brain-test.json) | 30 | Rating scale, one score | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/left-brain-right-brain-test) |
| [Narcissist Test](tests/narcissist-test.json) | 36 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/narcissist-test) |
| [Parenting Style Quiz](tests/parenting-style-quiz.json) | 16 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/parenting-style-quiz) |
| [People Pleaser Test](tests/people-pleaser.json) | 36 | Rating scale, several scores | CC-BY-4.0 + Public-Domain | [Take the free test](https://ioquiz.com/tests/people-pleaser) |
| [Perfectionism Test](tests/perfectionism.json) | 36 | Rating scale, several scores | CC-BY-4.0 + Public-Domain | [Take the free test](https://ioquiz.com/tests/perfectionism) |
| [What Is My Biggest Weakness?](tests/what-is-my-biggest-weakness.json) | 18 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/what-is-my-biggest-weakness) |
| [What Is My Hidden Talent?](tests/what-is-my-hidden-talent.json) | 18 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/what-is-my-hidden-talent) |
| [What Philosophy Am I?](tests/what-philosophy-am-i.json) | 16 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/what-philosophy-am-i) |
| [Which Chinese Philosophy Are You?](tests/which-chinese-philosophy-are-you.json) | 16 | Multiple choice, type result | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/which-chinese-philosophy-are-you) |

### Politics & Values

| Test | Questions | Format | License | Take it online |
| --- | ---: | --- | --- | --- |
| [Political Spectrum Test](tests/political-spectrum-quiz.json) | 36 | Rating scale, two-ended axes | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/political-spectrum-quiz) |
| [UK Political Quiz](tests/political-quiz-uk.json) | 48 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/political-quiz-uk) |
| [US Political Quiz](tests/political-quiz-us.json) | 48 | Rating scale, several scores | CC-BY-4.0 | [Take the free test](https://ioquiz.com/tests/political-quiz-us) |

---

Made by the [ioquiz](https://ioquiz.com) team. Found an error in a question? Open an issue. To try any of these tests with instant scoring, visit [ioquiz.com](https://ioquiz.com).
