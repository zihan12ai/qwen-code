# Stream recovery through an LLM gateway

[English](litellm-stream-error-recovery.md) | [简体中文](litellm-stream-error-recovery.zh-CN.md)

## Problem

The lab gateway turns an upstream truncated stream into HTTP200 SSE with an error body whose code is the string "500". Runtime does not recognize the nested string status. Even after normalization, ACP cannot replay delivered text because it cannot retract that text from clients.

## Decision

Normalize only strictly three-digit nested status strings in the 100–599 range, preserving explicit status precedence. For transient server failures raised while consuming an established stream, allow the existing continuation mechanism after partial prose: send the completed history and tool results, the partial assistant text, and the existing resume instruction. Consumers able to retract output still replay instead.

Reuse existing continuation limit 3 and backoff. Keep completed-answer, delivered-function-call, cancellation, authentication, overflow-compaction, and replay-budget guards. A server failure after a terminal finish remains an error, never a successful answer.

## Limits and validation

A model may ignore the resume instruction; this is best-effort continuation with existing overlap handling, not a provider-supported resume token. Re-sent tool results still count as model input. Completed tools are retained, not re-executed; tools from an incomplete model attempt are not resumed. No claim is made about the root cause of a historical Kimi incident.

Verify real SDK error classification, partial-text continuation with the same tool result, bounded repeated failures, fail-fast 401/403, and no continuation after delivered function calls or terminal finish. Verify the browser lab recovers without manual Continue execution and executes read_file exactly once.
