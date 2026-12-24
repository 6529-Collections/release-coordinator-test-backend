# Contributing to the Coordinator test backend

This repository is a sandbox. Help make the sample easier to understand and check
offline. A passing example here says nothing about a real deployment.

## Contributing inference

Use only fictional sandbox examples. Start with [`src/api.mjs`](src/api.mjs).

### Check the sample API response

Follow one field from the local sample data to the API response. Compare a fictional
value with a second value of the same type. Identify which response fields must change
and which must stay the same.

Show the expected and observed response shapes and isolate any mismatch in a local
fixture. Do not contact a product API or run a deployment workflow.

You can give an AI agent this starting prompt.

> Check whether the response reflects a change to a single fixture value. Identify the
> relevant source and one counterexample to try. Give me a plan, the expected result and
> what remains unverified. Use only public material. Do not post, push or take any live
> action.

## Share your work

Keep any change to the sandbox. Propose shared Coordinator changes upstream. Include the
revision, a small example, how you checked it and any limits. For a larger effort, share
one result before asking people or agents to divide the rest. Review every suggestion
yourself. Sign off your own commits under the [Developer Certificate of
Origin](https://developercertificate.org/). Keep private data and security concerns out
of public reports.
