# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** A/B Test

**Why:** An A/B test is the best fit because FinWise can compare its current onboarding experience against an improved, guided onboarding flow to determine whether the changes increase Onboarding Completion Rate. Randomly assigning new trial users to either experience provides a clean comparison of activation outcomes and helps determine whether more users reach their first cash-flow forecast. A Multi-Armed Bandit is unnecessary because the goal is to measure the impact of one onboarding approach, not continuously optimize across multiple variations.

_____

## Hypothesis + primary metric

If we Replace the current onboarding experience with a simplified, guided flow that helps users connect their business financial data, generate cash-flow forecast, and review their financial outlook for New FinWise trial users who are going through onboarding for the first time., we expect to see A higher percentage of trial users completing onboarding and reaching their first cash-flow forecast..

**Primary metric:** Onboarding Completion Rate

**Success threshold:** A 10% relative increase in Onboarding Completion Rate compared with the current onboarding experience.

_____

## Guardrail + read date

- **Guardrail:** Trial-to-Paid Conversion Rate must not decrease by more than 5% relative to the control group. This ensures that increasing onboarding completion does not come at the expense of attracting or retaining lower-quality trial users.
- **Read date:** Four weeks after launch, with no early decisions based on interim results. This allows the experiment to cover multiple full weekly cycles and gives users sufficient time to complete onboarding and progress through their trial.

_____

## Next moves

- **If it clears your threshold:** Roll out the simplified, guided onboarding experience to all new trial users. Then run a follow-up experiment to determine which onboarding steps or prompts most effectively help users reach their first cash-flow forecast and convert to paid customers.
- **If it doesn't:** Analyze where users are dropping off during onboarding to identify remaining friction points. Use those findings to revise the onboarding flow and test a different approach to helping users connect their financial data and reach their first cash-flow forecast.

_____
