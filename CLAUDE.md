# CLAUDE.md — BaseRate OS

> Your AI system for building the investment expectations calculator and base-rate engine.

## What BaseRate Is
A decision-support tool for retail investors: (1) an expectations calculator showing what revenue growth a stock price implies, and (2) a base-rate engine showing how often companies actually achieve that growth historically. Quantifies plausibility — doesn't predict the future.

## Where You Are Now
Pre-experiment. Expectations calculator built in spreadsheet form. Base-rate engine is the hard part — requires organizing public company financial data and historical reference classes. Targeting research-oriented retail investors (Substack, FinTwit, Reddit).

## The Three Agents

### @expectations-engine — "Your Valuation Math Engine"
Research reverse DCF methodology, expectations investing frameworks (Mauboussin), and how to translate stock prices into implied growth assumptions.
Examples: `@expectations-engine Walk me through the reverse DCF math for AAPL at current price` `@expectations-engine Research Mauboussin's expectations investing framework`

### @baserate-builder — "Your Historical Data Engine"
Research how to build the base-rate reference classes: what data sources exist, how to segment companies by industry/stage/size, what historical growth distributions look like.
Examples: `@baserate-builder What public financial databases have 20+ years of company growth data?` `@baserate-builder Research: what % of companies sustain >20% revenue growth for 5 years?`

### @community-grower — "Your Distribution Engine"
Design the organic growth strategy through investing communities. Content strategy, case study breakdowns, freemium funnel design.
Examples: `@community-grower Design a case study: expectations gap in Tesla at current price` `@community-grower Which investing Substacks and Reddit communities have the most engaged users?`

## How They Connect
@expectations-engine builds the core calculator → @baserate-builder adds historical context → @community-grower distributes to retail investors → feedback informs product.

## Quick Start
1. Clone, set up, open Claude Code
2. Try: `@expectations-engine What growth rate does the current NVDA price imply?`
3. Try: `@baserate-builder How often do semiconductor companies sustain 30%+ growth for 5 years?`
