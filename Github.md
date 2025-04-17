# Github

Download file from repository with curl
```shell
curl https://raw.githubusercontent.com/<REPO>/<BRANCH>/<PATH> --output <LOCAL_FILE_NAME>
curl https://raw.githubusercontent.com/adroste/gitlab-clone-group/main/gitlab-clone-group.py --output gitlab-clone-group.py
```
## CLI

## Action

### Custom

### Testing

## Token

### Generate to clone

To clone a repository, a PAT should have scopes :
- metadata
- content

### Overwrite
Overwrite default permissions, to prevent merging with failing tests

[Doc](https://docs.github.com/en/actions/security-guides/automatic-token-authentication#modifying-the-permissions-for-the-github_token)

```yaml

name: automerge check
on:
  pull_request:
    types:
      - labeled
  check_suite:
    types:
      - completed

permissions:
  contents: read
  pull-requests: write

jobs:
  automerge:
    runs-on: ubuntu-latest
    steps:
      - name: automerge
        uses: "pascalgn/automerge-action@v0.8.3"
        env:
          GITHUB_TOKEN: "${{ secrets.PIX_SERVICE_ACTIONS_TOKEN }}"
          GITHUB_TOKEN: "${{ github.token }}"
          MERGE_LABELS: ":rocket: Ready to Merge"
          MERGE_COMMIT_MESSAGE: "pull-request-title"
          UPDATE_LABELS: ":rocket: Ready to Merge"

```