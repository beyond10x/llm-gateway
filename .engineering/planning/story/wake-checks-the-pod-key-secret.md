---
format: aep.planning-md/3
id: story:wake-checks-the-pod-key-secret
kind: story
status: draft
title: A wake starts no pod whose key secret the provider does not hold
revision: 1
---
# Story: a wake starts no pod whose key secret the provider does not hold

## Found

On 2026-12-01 an owner wake of `qwen-128k` started an A40 pod on Secure Cloud. The pod loaded the
model for about 10 minutes, then the readiness probe's call was refused (`credential-refused`) and the
pod was terminated. The owner's status polling called the wake route again, which started a second
pod; it failed the same way about 9 minutes later.

- A pod reads its vLLM key from the Runpod secret `vllm_<alias>`, with `-` and `.` replaced by `_`
  (`crates/llm-gateway-cli/src/relaying.rs:263`, `secret_name`), passed as
  `{{ RUNPOD_SECRET_<name> }}` in `VLLM_API_KEY` (`crates/llm-runpod/src/request.rs:116-117`).
- The account held `vllm_qwen` and `vllm_inkling_pod`, and no `vllm_qwen_128k`. Adding a model to
  the configuration creates no secret and checks for none.
- The refusal is seen only once the pod answers its probe (`crates/llm-runpod/src/provider.rs:316`),
  after the model has loaded, so each attempt is billed for the whole load.
- The wake route answers 202 `starting` again after a failed start and submits a new pod, so a
  caller that polls the wake route for its phase starts one pod per failure.

## Outcome

Before a wake (or a start on request) submits a pod, the gateway checks that the provider holds the
secret the pod will read. When it does not, the wake answers a refusal naming the missing secret and
no pod is created. A start that ended `credential-refused` is not submitted again by a later wake of
the same model until the owner clears it, and the owner reads the model's phase from a route that
starts nothing.

## Acceptance

1. With an emulated provider that holds no secret `vllm_m`, `POST /v1/models/m/wake` answers a
   refusal whose code names the missing secret, and the emulated provider records 0 pod creates.
2. With the secret present, the same wake submits 1 create, as today.
3. After an emulated start that ended `credential-refused`, a second wake answers a refusal and
   submits no create; it submits again only after the owner's clear.
4. A read of the model's phase (a `GET` route) after item 3 reports the failed start and its reason
   and submits no create.

## Scope

`crates/llm-gateway-cli/src/relaying.rs` (wake route, `secret_name`), `crates/llm-runpod/src/pool.rs`
and `provider.rs` (the start and the refusal), `crates/llm-runpod/src/emulated.rs` (an emulated
secret list), and the wake tests (`adversary_w12_wake.rs`).
