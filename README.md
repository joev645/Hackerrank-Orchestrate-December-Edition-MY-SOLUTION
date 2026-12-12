# Hackerrank-Orchestrate-December-Edition-MY-SOLUTION
# Campaign Budget Agent  A draft solution for the HackerRank Orchestrate December 2026 challenge


# Campaign Budget Agent

A draft solution for the HackerRank Orchestrate December 2026 challenge,
"Are the Campaigns Working?"

## The problem
A marketing agency has 30 client campaigns, each with a budget, a result to
improve and a second metric to protect. For each of 500 requests, decide which
ads to fund, where to run them and how to split the money, using only evidence
available on the decision date.

## The solution
A rule-based agent in standard-library Python. It calls no AI model at run time.

1. Retrieves the brief, placements, delivery and outcome reports, spending
   limits and completed A/B tests, all cut off at the decision date.
2. Funds only eligible options with confirmed results within the client's limit.
3. Fills the budget with the most efficient options first and leaves
   unsupported money unallocated.
4. Explains each plan with metrics, evidence IDs, test findings or proposals,
   and a platform feasibility status.

A separate evaluator re-checks dates, calculations, eligibility, caps, budget
totals and whether a better allocation exists, assuming past cost per result
holds.

## Results
- Allocations match the worked plans on 37 of 37 sample requests
- All 500 scored requests pass the automated consistency checks
- Repeat runs produce identical output

The rules were designed after reading the samples, and these checks do not
predict the challenge score.

## Run
Place the challenge `dataset/` folder beside `code/`, then:

    python3 code/main.py
    python3 code/evaluation/main.py

## Limitations
- Images and video frames are not inspected
- Creative suggestions and test proposals are templated
- Projections assume historical performance holds

## Credits
Built with help from an AI assistant (Claude). Challenge and data by HackerRank.
