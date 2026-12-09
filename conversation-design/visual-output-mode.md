# Visual Output Mode

This document defines how the website voice agent can produce live on-screen visual outputs in the style of the 1mind references.

The reference pattern is not just a chatbot.

It is:

- conversation on the left
- a live visual canvas on the right
- slide-like cards that change based on the conversation
- a presenter flow that feels tailored in real time

## Purpose

Visual output mode should help the agent:

- explain complex ideas quickly
- make fit and process easier to grasp
- show structured outputs without sounding abstract
- create a stronger demo effect on the website

## Best Use Cases

Strong uses:

- implementation flow
- trust and proof summaries
- fit and qualification explanation
- friction calculator results summary

Weak uses:

- raw long-form text
- complex legal language
- highly tentative or unapproved claims

## How It Should Work

The voice agent should not directly "draw" visuals.

Instead, it should produce a structured presentation payload that the front end renders.

Recommended flow:

1. gather the needed inputs in conversation
2. convert them into a structured object
3. choose a visual template
4. send the payload to the front end
5. let the front end render the card, table, or comparison view

## Pricing Visuals

None. The agent does not show prices, bands, tiers, estimates or pilot comparisons in any form (Polly, December 2026). Pricing questions route to a conversation with Polly.

## Recommended Front-End Components

If implemented in the website app, the front end should support:

- title plus subtitle hero card
- two-column explanation card
- tier table
- comparison cards
- simple bar or step chart
- metrics tiles

These should be template-driven rather than free-form generated each time.

## Why Template-Driven Is Better

Template-driven visuals are safer because they:

- reduce hallucinated numbers
- keep layout consistent
- protect brand style
- allow content approval
- make engineering simpler

## Pricing-Specific Guardrail

The agent never renders pricing visuals. It should not render:

- prices, bands, tiers or estimates
- pilot or trial terms
- internal cost assumptions
- ROI claims that are not approved

## Conversation Pattern

Good flow for a pricing question:

- say pricing depends on headcount and timing, and is a fixed fee
- ask what they are looking at (a deal, a portfolio company, a whole organisation)
- route to Polly for a scoped number

## Fallback

If visual rendering is unavailable, the agent should still be able to:

- explain how the diagnostic works in plain language
- provide a text summary
- offer a follow-up conversation
