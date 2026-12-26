---
tag: release-pipeline
author: jay-flowers
category: gotcha
created_at: 2026-12-26T18:42:30Z
identity: release-pipeline-20261226T184230-jay-flowers
tier: draft
as_of: "gaze@f5c0440c891e4c8ae7c6fe0e82933de4f459a453"
---

The validate-ai-report-default.sh release gate parses the reusable workflow's gaze-version default with an indentation-sensitive awk block scan: it starts a block at the `gaze-version:` key line, skips blank and comment lines at any indent (so the keep-equal-to-release-tag comment block sitting between the key and `default:` is fine), ends the block at the first non-comment line indented no deeper than the key, and requires exactly one parsable `default:` in the whole file. Editing that region must keep the `default:` line indented strictly deeper than the `gaze-version:` key (currently 8 vs 6 spaces) and must not introduce a second gaze-version block — otherwise the gate fails with "found 0"/"found N" (exit 2) at release time, or the quoted value with quotes stripped must equal the tag exactly (exit 1 otherwise). Verified while reviewing the v2.10.0 default bump (gaze PR #558); the adjacent comment block and quoted "v2.10.0" value pass the gate for tag v2.10.0.
