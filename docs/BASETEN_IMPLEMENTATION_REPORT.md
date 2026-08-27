# Baseten Implementation Report

## Executive Summary

OpenAI-compatible Baseten deployment inference provider with explicit model and
endpoint configuration.

## Official API Evidence

- https://docs.baseten.co/api-reference
- https://docs.baseten.co/development/model-apis/overview
- https://docs.baseten.co/development/model-apis/openai

## Evidence Date

2026-08-27.

## Protocol Classification

OPENAI-COMPATIBLE PRIMARY with deployment endpoint semantics.

## Native Center / Coverage

Deployed model invocation, endpoint selection, bearer auth, and native response
metadata.

## AI SDK Applicability Matrix

| Operation | Classification |
|---|---|
| Deployment chat | AI SDK CHAT MAPPABLE |
| Deployment management | NATIVE ONLY / not claimed |

## Public Exports / Dependencies

`create_client`, `chat`, `baseten_provider`, `baseten_driver`; Kujo `>= 1.0.2`;
immutable AI SDK `github:kujolang/ai-sdk@v1.1.0`.

## Authentication / Security

`BASETEN_API_KEY` Bearer auth, HTTPS endpoint policy, embedded credential
rejection, and redaction are covered by deterministic tests.

## Tests / Distribution

Four deterministic tests pass. Clean-room install, lockfile reinstall, installed
smoke, and immutable tag evidence are completed by the release loop.

## Live Validation

SKIPPED — credentials/environment unavailable.

## AI SDK Changes / Kujo Changes / Kennel Changes

None.

## Contract Conformance / Limitations

See `BASETEN_PROVIDER_PACKAGE_CONFORMANCE.md`. Deployment management, model
catalog, and non-chat task endpoints are outside this early release.
