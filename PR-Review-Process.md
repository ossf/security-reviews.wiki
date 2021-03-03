This page describes the process we will follow when reviewing pull requests.

### Goal

Our overall goal is to ensure that all reviews contributed to this project
meet a consistent quality bar. We don't want this to be overly burdensome,
but we also want readers of the reviews to have some trust in the content.

### Policies

1. Any pull request that contains a new or substantially updated review must
   contain only that review. Please do not submit a pull request with
   multiple reviews without checking with us first. This will allow us to
   more efficiently and effectively review the content to ensure it meets
   the bar.

2. All pull requests with review content will remain open for a minimum of
   one week to ensure adequate time for feedback from the community and
   maintainers before being merged.

3. All pull requests with review content must be approved by at least
   two project maintainers before being merged. For reviews submitted by a
   maintainer, only one additional reviewer is necessary. 

### Quality Bar

When evaluating whether a submitted review meets the quality bar, maintainers
will consider the following:

* **Evidence-based**: While opinions are allowed, all opinions must be
  clearly supported by specific evidence. That evidence could be
  analysis of source code (showing code snippets is recommended), fuzzing results, and so on.
  The opinions can be positive or negative, but they must be evidence based.

* **Credibility**: Does the content appear to be credible? For example, if a
  review just contained the text, "Project X has lots of vulnerabilities. Don't
  use it", the maintainer should request clarification and expansion of the
  content until it provides the reader with sufficient information to understand
  the risk. Such an explanation need not be exhaustive. For "positive" reviews

* **Reasonable**: Does the content sound reasonable? For example, if
  there are obvious incorrect assertions or poor advice ("Enable 'strict mode'
  to prevent SQL Injection attacks", "Switch from HTTPS to HTTP to improve
  performance"), then the maintainer should request changes, and the conversation
  should continue within the pull request until it is resolved.

* **Not a 0-Day**: Does the submission appear to comply with the
  [Disclosure Policy](Disclosure-Policy)? This essentially means, "does the
  submission contain a newly-disclosed vulnerability? If the submission appears
  to violate this policy, it will be closed. The submitter may open an Issue
  to discuss the matter. If the submission is particularly sensitive, a maintainer
  may request GitHub perform a "hard delete" of the PR, but we make no guarantee
  that the content will not be available. **Please, reflect on the nature of the
  content you intend to submit, and ask us if you have any doubts.**

It would be infeasible for the reviewer of a pull request to "re-evaluate" the
package from the submitted review to "double-check" the work product. As such,
submissions by new contributors may be subject to additional scrutiny.

Please note that this quality bar is subject to change over time.

