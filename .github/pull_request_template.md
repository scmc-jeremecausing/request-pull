name: PR Checklist Gate

on:
  pull_request:
    types:
      - opened
      - edited
      - reopened
      - synchronize
      - assigned
      - unassigned
      - labeled
      - unlabeled
      - review_requested
      - ready_for_review

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

permissions:
  pull-requests: read

jobs:
  verify-metadata:
    if: ${{ !github.event.pull_request.draft }}
    runs-on: ubuntu-latest
    steps:
      - name: Check assignee, reviewers, and labels
        uses: actions/github-script@v7
        with:
          script: |
            const pr = context.payload.pull_request;
            const errors = [];

            if (!pr.assignees || pr.assignees.length === 0) {
              errors.push('Missing assignee.');
            }

            if (
              (!pr.requested_reviewers || pr.requested_reviewers.length === 0) &&
              (!pr.requested_teams || pr.requested_teams.length === 0)
            ) {
              errors.push('Missing requested reviewer or team.');
            }

            if (!pr.labels || pr.labels.length === 0) {
              errors.push('Missing PR label.');
            }

            if (errors.length > 0) {
              core.setFailed(errors.join('\n'));
              return;
            }

            core.info('PR metadata verified: assignee, reviewer/team, and label are set.');

  verify-checklist:
    if: |
      !github.event.pull_request.draft &&
      github.event.action != 'assigned' &&
      github.event.action != 'unassigned' &&
      github.event.action != 'labeled' &&
      github.event.action != 'unlabeled' &&
      github.event.action != 'review_requested'
    runs-on: ubuntu-latest
    steps:
      - name: Verify top-level checklist boxes are checked
        uses: actions/github-script@v7
        with:
          script: |
            const body = context.payload.pull_request.body || '';
            const unchecked = (body.match(/^- \[ \]/gm) || []).length;
            const checked = (body.match(/^- \[x\]/gim) || []).length;

            if (checked === 0 && unchecked === 0) {
              core.setFailed('PR description is missing the required checklist template.');
              return;
            }

            if (unchecked > 0) {
              core.setFailed(`PR checklist incomplete: ${unchecked} unchecked top-level item(s) remaining.`);
              return;
            }

            core.info(`All ${checked} top-level checklist items verified.`);
