---
title: Journey corrections
description: How to keep a corrected model expectation with the original application for future rebuilds.
kind: reference
area: reference
date: 2026-12-30
---

# Journey corrections

**Applies to:** CodeLead 0.1 and later

A model draft can predict the wrong page after a form submission. If you check the old application and correct the expected page in a rebuild, you can keep that correction for later rebuilds.

## Save one expectation

1. In the rebuild's `docs/codelead/rebuild/journeys.json`, change the `expect` list on a step whose journey has `source.kind` set to `model`. Leave its actions alone. Copy the step's ID.
2. In the rebuild, run [`codelead rebuild journeys --keep-expectation <STEP>`](../cli/codelead-rebuild-journeys.md). Compare the current draft with your edit and check the destination. Type `yes` to save. Without interactive confirmation nothing is written.
3. Review and commit `docs/codelead/rebuild/journeys.corrections.json` in the old application. Take this file with the project to another machine. For a read-only source, add `--export <FILE>` to the command, then transfer that new file to the same location in the old application.
4. In an existing rebuild, run `codelead rebuild journeys --refresh`. A new rebuild reads the corrections during setup. Check the list of applied and omitted steps.

Run `codelead rebuild journeys --prove` from the rebuild against a resettable copy of the old application. The walk submits forms and can change data. A corrected step can judge the rebuild only after the current definition passes there. The same rule applies to steps imported with `--refresh --include-recordings`.

For example, after editing the `open` step, run `codelead rebuild journeys --keep-expectation open`. The destination depends on where the old application lives.

```text
Original model step visit/open. Check this current draft against your edit.
Draft: [{"path":"/queue"}]
Replacement: [{"text":"Ready"}]
Destination: /example/old/docs/codelead/rebuild/journeys.corrections.json
Save this expectation? Type yes to confirm:
```

## File format

The schema is `codelead.journeys-corrections/1`. Each item of the `corrections` list has five fields.

| Field | Meaning |
| --- | --- |
| `kind` | Always `model`. Recorded and Explorer journeys are outside this command. |
| `journey` | Original journey ID in `journeys.draft.json`. |
| `step` | Original step ID before the merge renames conflicting IDs. |
| `base` | SHA-256 fingerprint of the original step with object keys sorted. |
| `expect` | Replacement list of [expected outcomes](journeys-format.md). |

For the example above, the file looks like this. CodeLead calculates `base` from your draft, so the example fingerprint will differ.

```json
{
  "schema": "codelead.journeys-corrections/1",
  "corrections": [
    {
      "kind": "model",
      "journey": "visit",
      "step": "open",
      "base": "34fa0894f51edffa2162856997163fa6536e3a7fdbcc8012705386fb0c48cabc",
      "expect": [{ "text": "Ready" }]
    }
  ]
}
```

A rebuild records the affected step IDs in each journey's `proofRequired` list. Older CodeLead versions refuse a journeys file with this field. Use a version that supports journey corrections on every machine that reads the rebuild.

Leave accounts, credentials and private data out of expectations. The command checks for known account values and secrets. Review the wording before sharing it.

## When the draft changes

Running `codelead model` replaces the draft and leaves the corrections file alone. Setup, comparison and refresh use the corrections in memory before duplicate journeys are removed. A missing, ambiguous or changed step is left out with a reason. If the draft now predicts the right result, the correction is redundant. An unsupported file version applies nothing. Use a compatible version to read it.

## Resolve a conflict

A conflict stops the refresh and leaves your copy unchanged. Back up your copy first. Compare the named step in the rebuild's `journeys.json` with the old application's `journeys.draft.json` and the entry in `journeys.corrections.json`. The saved entry uses the original IDs.

- To keep your edit when only the draft expectation changed, run `codelead rebuild journeys --keep-expectation open` again in the rebuild, using your local step ID. Check the draft, previous correction and proposed replacement. Type `yes` to replace the saved entry.
- To take the draft, delete the matching object from the `corrections` array. Restore the draft expectation in the local step. Keep any other entries. If you want the saved expectation instead, copy it into that step and retain its saved entry.
- If the step disappeared or its actions or user changed, remove the obsolete entry. Compare the new journey with your backup. Reconcile the local journey with the new draft before saving any new expectation. If you need to remove a local journey, check its dependencies first.

Run `codelead rebuild journeys --refresh` in the rebuild, review the result, then run `codelead rebuild journeys --prove` there. A failed proof reports what the old application did. Correct or drop the expectation before retrying. A signed-out walk cannot establish signed-in behaviour. An unattended run can read saved corrections but cannot save one.

## See also

- [Compare, refresh and prove journeys](../cli/codelead-rebuild-journeys.md)
- [Journeys format](journeys-format.md)
