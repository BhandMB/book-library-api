# Book API OpenAPI Contract Review and Breaking Change Policy

## Purpose

Define how API changes are reviewed for compatibility with existing clients.

## Contract inventory

Maintain an OpenAPI specification for public endpoints, including authentication requirements, request validation, response schemas, pagination, and error formats. Verify the generated specification against actual controller behavior.

## Change classification

Treat removal or renaming of fields, changed types, stricter validation, altered status codes, and changed pagination semantics as potentially breaking. Adding optional response fields may be compatible for tolerant clients but still requires review.

## Review checklist

- Compare the proposed specification with the released version.
- Identify affected client versions and generated SDKs.
- Check nullable and required field changes.
- Verify examples and error responses.
- Define deprecation and removal dates where applicable.
- Include a migration note for client developers.

## Verification

Run schema validation and contract tests against representative requests. Test old clients against the new server where compatibility is promised. Keep release notes tied to a version or commit.

## Acceptance criteria

Every API release has a reviewed specification diff, compatibility classification, migration guidance, and contract-test evidence.
