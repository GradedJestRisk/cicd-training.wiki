# Github

## Clone a repository

### ssh

Generate SSH key
```
ssh-keygen -t rsa -b 4096 -C $COMMENT -f $KEY_FILE_PREFIX
```

I suggest, to revoke on a fine-grain basis, to create one key :
- per Github account;
- per laptop.

I suggest
- as $COMMENT: `$GITHUB_USER_IDENTIFIER@$LAPTOP_DESCRIPTION` 
- as $KEY_FILE_PREFIX `id_rsa-$COMMENT` 

It will generate:
- public key as $KEY_FILE_PREFIX.pub
- private key as $KEY_FILE_PREFIX (no extension)

Add **public** key to Github (UI)

Add **private** key to agent
```
ssh-add $KEY_FILE_PREFIX
git clone git@github.com:$USER_IDENTIFIER/$REPOSITORY_NAME.git
```

### https
Some organizations doesn't allow SSH, so you should use `https`.

To clone a public repository using `https`
```shell
git clone https://github.com/$USER_IDENTIFIER/$REPOSITORY_NAME.git
```

To clone a private repository using `https`
- create a PAT with repositoring cloning scope
- supply PAT in `clone`

```shell
git clone https://$USER_IDENTIFIER:$PAT@github.com/$USER_IDENTIFIER/$REPOSITORY_NAME.git
```

## Donwload file

### curl
Download file from repository with curl
```shell
curl https://raw.githubusercontent.com/<REPO>/<BRANCH>/<PATH> --output <LOCAL_FILE_NAME>
curl https://raw.githubusercontent.com/adroste/gitlab-clone-group/main/gitlab-clone-group.py --output gitlab-clone-group.py
```

## UI

Add link to 
- a file `$FILE`
- in a path `$PATH`
- from a commit `$COMMIT_SHA` 
- to a line `$LINE`

https://github.com/$OWNER/$REPOSITORY/blob/$COMMIT_SHA/$PATH/$FILE#L$LINE

https://github.com/1024pix/pix-db-stats/blob/36c673e75f9013a495b4abd104847a8382cc4b3d/lib/infrastructure/database-stats-repository.js#L63

### Search

All markdown files owned by me
````text
owner:GradedJestRisk jq path:*.md
````
https://docs.github.com/en/search-github/github-code-search/understanding-github-code-search-syntax

### Diff


## CI

## Templates

### NodeJs

### Java

#### Maven
https://github.com/OpenLiberty/ci.maven/pull/1622/files#diff-5dbf1a803ecc13ff945a08ed3eb09149a83615e83f15320550af8e3a91976446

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