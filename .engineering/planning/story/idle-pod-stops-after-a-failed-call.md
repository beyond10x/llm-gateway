---
format: aep.planning-md/3
id: story:idle-pod-stops-after-a-failed-call
kind: story
status: draft
title: An idle on-demand pod stops within its idle timeout, and a failed call leaves no open reservation
relations:
- decomposes: epic:hosting
revision: 1
---
## Defect

On 2026-11-30 an on-demand pod of model `qwen` ran idle past its model's idle timeout and was
not stopped by the gateway. A consumer also reports a 10 USD booking on calls that failed.

Observed, gateway 0.27.0 (`b10x-llm-gateway serve`, running since 2026-11-27):

- The spend ledger records deployment `qwen-14`, pod `j4gmivy0cnpkpq`, started 13:52:12 UTC,
  `stopped_ms` null.
- The model's settings: `idle_timeout_minutes = 10`, `context_window = 65536`,
  `price_per_hour_usd = 3.19`.
- The consumer's last call on that pod ended about 14:13 UTC (its report). At 14:33 UTC Runpod
  still listed the pod `RUNNING` (A40, 0.59 USD/h). The operator stopped it by hand at
  14:33:54 UTC; the ledger still holds no stop for it.
- The separate watchdog unit (`story:pod-watchdog`) was not running on the host
  (`systemctl --user is-active llm-gateway-watchdog.service`: `inactive`), so nothing stood behind
  the gateway's own idle stop.
- The pod's profile served `max_model_len` 32768; the consumer's calls carried about 78,000
  tokens and failed with "maximum context length is 32768 tokens". The model's
  `context_window` says 65536, which the profile does not serve.
- The consumer's ledger booked 10,000,000 micro-USD for each of two `units.review` calls
  (14:10:35 and 14:15:56 UTC) that failed on that context error. Whether the 10 USD is a
  reservation the gateway answered and never settled, or the consumer's own default on an
  error answer, is not established here.

## Outcome

An idle on-demand pod stops within its model's idle timeout after its last finished call, and the
ledger records the stop. A call that fails before the model produced tokens is settled at what the
gateway knows it cost, never left at its reservation.

## Acceptance

1. Against the emulated Runpod, a pod whose last call finished `idle_timeout_minutes` ago with
   none in flight is stopped by the gateway, and its ledger row carries `stopped_ms`.
2. The same holds after a call that the upstream refused with a context-length error.
3. A call refused for context length is answered with its error and leaves no open reservation;
   the settled amount is reported to the caller.
4. A model whose `context_window` exceeds the `max_model_len` of every profile it may start on is
   refused at config load, naming both numbers.
