# D30. A workflow publishes the release of a pushed tag

Status: Decided.

The maintainer decided this for all of the projects on 25 December 2026. When a version tag is pushed, `.github/workflows/release.yml` publishes the GitHub release. The title is the name of the tag, and the text is the message of the tag.

## Reason

An agent session cannot publish a release, because its access to GitHub is read-only. The push of a tag needs the approval of the maintainer, and that approval is also the approval to publish. The workflow uses the token that GitHub gives to each run, so no machine needs a new credential.

## Rejected

- Access to write releases for an agent session. It puts a credential on the machine that can do more than one approved push.
- A tag with only its name as the message, as in v0.4.0 to v0.4.3. The release then has no notes, so the workflow refuses such a tag.

## Consequence

The notes are written before the tag and not after it. The workflow must be in the commit of the tag, so a tag on an older commit does not start it. The workflow does not wait for the tests. Make sure that the Test and macOS workflows passed for the commit before you push its tag (D29).
