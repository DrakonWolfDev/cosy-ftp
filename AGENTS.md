# Agent instructions

## Release workflow monitoring

- Before creating a release tag, monitor the first full verification run for the release commit through completion. Do not tag unless both Windows and Linux jobs are green.
- After that green run, create and push the approved release tag. The tag-triggered release workflow deliberately repeats the package build and verification from the exact tagged source.
- Do not continuously watch that duplicate tag-triggered workflow from start to finish unless the human explicitly asks you to monitor it.
- Once the tagged workflow has started and its preflight has passed, give the human its GitHub Actions link, explain that it continues independently, and hand off routine monitoring to them. It is acceptable to end the turn at that point.
- Do not claim that the tagged release completed or published unless this has actually been checked. Ask the human to report any failure, then investigate and fix that specific failure when requested.
- A reported failure, an explicit monitoring request, or evidence that preflight did not pass overrides this handoff rule.
