# team-c-config

What runs on TEST, UAT and PROD for all applications of `team-c`. Argo CD pulls it from `main`. One folder is one application.

| File | Who changes it |
|---|---|
| `<application>/envs/<env>/image.yaml` | The pipeline, through a pull request. PROD needs the approval of `platform-owners` |
| `<application>/base/values.yaml`, `<application>/envs/<env>/values.yaml` | The team: number of pods, memory, settings |
| `<application>/platform.json` | `platform-owners`: which images and which code repository are allowed |
| `chart/` | `platform-owners`. It is a copy of the standard and the check compares it |

Going back to an earlier version: revert the pull request that brought the new one.
