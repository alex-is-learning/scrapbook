---
date: 2026-11-17
---
- [[Log per day - 2026]]

# What this is
- A how-to guide that I made from Michael Nielsen's essay [Augmenting Long-term Memory](https://augmentingcognition.com/ltm.html) (2018)
- The essay is about 17,000 words. This note keeps the method and drops the history
- Nielsen says that these are his personal rules of thumb, not a controlled study
- He uses Anki. The method works in any spaced-repetition app
- The main idea: **do not try to understand a hard text in one read. Read it many times. On each pass, make cards for only the things that are easy to understand on that pass**

# The main method: read in passes, from shallow to deep
- Nielsen knew nothing about the game Go or about reinforcement learning. He had to write an article about the AlphaGo paper
- This is how he read the paper

## Pass 1. Skim
- Read fast. Do not try to understand everything
- Look for two things
	- The names of the most important ideas and techniques
	- Basic facts that are easy to understand and clearly useful
- Make a card for each basic fact. His first cards:
	- "What's the size of a Go board?"
	- "Who plays first in Go?"
	- "How many human game positions did AlphaGo learn from?"
	- "What were the names of the two main types of neural network AlphaGo used?"
- Search Google or Wikipedia when a term is new

## Passes 2 to 6. Go a little deeper each time
- Read the paper again, fast
- If something is not easy to understand, do not stop. Continue to read
- On each pass, more of the paper is easy, because the cards from the last pass are now in memory
- Make cards for the new things that are now easy
- Nielsen made five or six of these fast passes

## Then: one thorough read
- Now read to understand the paper in detail
- This read is still hard work. But it is much easier than a cold read, because the background is in memory

## Then: a second thorough read
- More of the paper becomes clear
- The cards change. They start as basic facts. They end as high-level questions about the design, the limits, and possible research directions

## The result
- Total: several hundred cards, and a few days of work across a few weeks
- About a year later, two follow-up papers were released. He got a good understanding of them in less than an hour
- He also says that the confidence that the knowledge will stay makes the reading more enjoyable

# Use it for a project that you care about
- Nielsen read the paper because he had an article to write
- Cards made for a real project are better. You care about the answers
- Cards made because you "should" know a subject are "cold and lifeless". He tried this many times and it failed
- Do not collect knowledge for an imaginary future use

# The shallow read (most reading is this)
- Time: 10 to 60 minutes for each paper or article
- First, look at it for a few minutes. Does it contain a new idea, question, method or result for your project? If not, stop
- Do not read every word. Take cards from the abstract, the introduction, the conclusion, the figures and the figure captions
- Make 5 to 20 cards about the core claims and ideas
- **If you cannot find 5 good cards, make none.** One or two cards from a source become isolated and you fail them later
- When a source stops giving value, change to a different source. Do not finish it only to finish it

## Do not memorise things that are possibly wrong
- Put the source in the question
	- Weak: "What is the average age at which physics Nobel winners made their discovery?"
	- Better: "What does Jones 2011 claim is the average age at which physics Nobelists made their prizewinning discovery, over 1980-2011?"
- "The paper claimed 48" is a fact. "The number is 48" is possibly not
- If you doubt the analysis, add a card about why the measurement is difficult

## Make cards from figures
- Question: "Visualize the graph Jones 2011 made of..." Answer: the image
- You pass if your mental picture has about the same shape

# To learn a full field
1. Start with one truly important paper. Give it the full method above
2. Do the same for the best 5 to 10 papers in the field
3. Between them, do shallow reads of tens of less important papers
4. Make cards for the open problems, the tricks, and the things that the field does not see
- The deep reads teach what a strong result in the field looks like
- The shallow reads show which papers are important, and what normal progress looks like

# How to write a good card
- **Make each card atomic.** One idea in the question, one idea in the answer
	- Nielsen failed this card again and again: "How to create a soft link from linkname to filename?" → `ln -s filename linkname`
	- He split it into two cards and passed both
		- "What's the basic command and option to create a Unix soft link?" → `ln -s`
		- "When creating a Unix soft link, in what order do linkname and filename go?" → `filename linkname`
	- When you fail an atomic card, you know exactly what you did not know
- **Keep the larger question too.** It connects the atomic cards
- **Never add one card alone.** Add at least two for a new idea, and preferably three or more. A single card has no connections, and you fail it
- **Do not write yes/no cards.** Change the question. Ask for an example, a definition, or the case where the answer is different
- **Ask the same thing in more than one direction.** "What does Jones 2011 claim?" and "Which paper claimed X?" make different connections in memory
- **Connect the fact to other facts.** Telstar went into orbit in 1962, five years after Sputnik and one year before ASCII
- **Names are important.** Names are the base for the remaining knowledge. Add them
- **Write your own cards.** To write the card is part of how you understand the subject. With a shared deck, you lose that step
- **Use two card types only:** question and answer, and cloze (fill in the blank). Nielsen uses almost no other feature

# What to add
- If a fact is worth 10 minutes of your future time, add it. A card costs 4 to 7 minutes of review in 20 years
- If a fact is striking, add it. Do not calculate
- Add things that help your long-term goals. "We become what we remember"
- Talks: set a quota of at least 3 good cards for each talk. Long conversations: at least 1. The quota makes you listen
- In a talk or conversation, write a quick note. Make the cards later
- Books: select carefully. If you make cards for everything, the book takes too long
- Old notes from books you read years ago: these convert to cards quickly

# What cards cannot do
- A card teaches you a fact. It does not teach you a skill
- To learn a process, do the process on real problems. Cards make the practice faster
- For a tool or an API: start the real project first. Add cards only for things that you use again and again

# The daily habit
- Nielsen: about 10,000 cards in 2.5 years. Review takes 15 to 20 minutes each day
- If review is regularly more than 20 minutes, you are adding cards too fast
- He does his reviews on a phone: on a walk, in a queue, on public transport
- Use one large deck. Mixed subjects do no harm
- At the start, use no plugins and no advanced features. The large gain comes from the basic use
- After a long break, do not try to clear the backlog in one day. Set a daily quota and increase it: 100, 150, 200, 250, 300
- A good first project: choose one short, useful book and learn most of it. Nielsen used a pocket guide to the Unix command line. That project made the habit permanent

# Why it works
- Memory decays on a curve. Each successful recall makes the decay slower
- The app shows a card again when you are near to forgetting it. The gaps grow: 1 day, 2 days, 6 days, 2 weeks, and then months and years
- Nielsen's claim: the largest barrier to understanding a new field is frequently poor memory of the basics. People think that they are stuck on hard ideas. They are stuck on the notation and the vocabulary
- Experts hold many "chunks" in memory. A situation that looks complex to a beginner looks simple to them

# The one-page version
1. Choose a project that you care about, and a source that helps it
2. Skim. Make cards for the easy facts and the names
3. Skim again, 4 or 5 more times. Each time, make cards for the things that are now easy
4. Read thoroughly, one time or two times. Make higher-level cards
5. Each card: one idea, not yes/no, never alone, source in the question if the claim is uncertain
6. Review each day. If it takes more than 20 minutes, add fewer cards
