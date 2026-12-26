# Rust SDK design

## Client and resource boundaries

- Give users one clear construction path. Reuse validated configuration
  when creating multiple clients. Reuse the transport and its connection
  pool across requests. Document endpoint overrides, timeouts and defaults.
- Group operations by resource. Keep transport details behind typed requests,
  responses and errors. Distinguish transport failures, authentication,
  rate limits, API responses and decoding failures. Preserve useful status
  and request IDs while excluding secrets from errors, Debug and tracing.
- Offer page-wise access for large collections. Test empty pages, repeated
  cursors and termination. Stream large bodies with bounded buffering and
  test cancellation and partial transfers.

## Retry decisions

Check whether repeating the operation is safe and whether its body can be
replayed. A timeout after sending a write can leave the outcome unknown.
Require an explicit replay guarantee before retrying such a request.

Bound attempts and total elapsed time. For a retryable response, accept
valid Retry-After delays in seconds or as an HTTP date. If the server asks
for longer than the remaining budget, return the original error. For
invalid, overflowing or repeated headers, preserve the server error and
avoid guessing a delay. An HTTP date itself contains a comma.

Use a local mock and controlled clock to exercise success, malformed
responses, exhausted budgets and the cases above. Assert the request
count as well as the final error. Keep live credentialed tests opt-in.

## Generated API clients

Record the upstream schema revision, generator version and regeneration
command. Keep handwritten transport, policy and extensions separate from
generated resource bindings. Fix the schema input, overlay or generator
when the output is wrong. Regenerate from pinned inputs and review public
API changes, including feature gates and endpoint-specific headers.

Verify a second run produces no diff. Separate reproducibility checks from
network-dependent upstream drift checks. Test representative requests and
responses against fixtures so a clean regeneration cannot mask an incorrect
wire format.
