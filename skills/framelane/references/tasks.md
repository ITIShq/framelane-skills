# Tasks

What `run_task` answers for every kind, and how to use its outputs. One kind's own fields, models and limits are in `task_types.<kind>`.

## Outputs

A task returns at once: its file outputs are already in `assets`, pending at their final `source_url`, so you can place them in a project now. A render that names one answers `asset_not_ready` until they land. Wait with `wait_for_task`; data comes back in `result`.

## Variants

A clip result is a variant, carrying `parent_id` and `variant`, never a replacement: point the layer at its asset id to use it. The same request on the same asset returns the stored one.

## A model no kind covers

A model no kind covers runs as the `model` kind: `task_types.model` lists them, and `task_types.model.<id>` gives one model's inputs.

## Failures

On failure, the task's `error` says, as retryable, whether running it again is safe. A `content_policy` refusal is never resubmitted.
