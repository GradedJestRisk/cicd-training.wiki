[https://docs.gitlab.com/ee/ci/caching/#how-archiving-and-extracting-works Cache introduction]

Monorepo
* [https://aarongorka.com/blog/gitlab-monorepo-pipelines/ using DAG]
* [https://darekkay.com/blog/gitlab-ci-monorepo-config/ single-step]

## CLI

### Install

```shell
sudo snap install glab
glab auth login
```

### Clone

Clone a repository
```shell
glab repo clone 
```

Clone all repositories of a group
```shell
glab repo clone --group <group> --paginate --preserve-namespace --archived=false
```

## List my merge request  
https://gitlab.com/gitlab-org/cli/-/tree/main/docs/source/mr

```shell
glab mr list
```

## Scripts 

From SO https://stackoverflow.com/questions/29099456/how-to-clone-all-projects-of-a-group-at-once-in-gitlab

Get group id
- API: https://gitlab.com/api/v4/groups/
- GUI: Actions / Copy group ID

### Clone all repositories in group

https://docs.gitlab.com/ee/api/groups.html

List repositories that will be cloned
```shell
curl --silent --header "PRIVATE-TOKEN: $GITLAB_PAT" https://gitlab.com/api/v4/groups/$GROUP_ID \
 | jq -r ".projects[].ssh_url_to_repo"
```

With subgroups (does not work)
```shell
curl --silent --header "PRIVATE-TOKEN: $GITLAB_PAT" https://gitlab.com/api/v4/groups/$GROUP_ID\?include_subgroups\=true \
 | jq -r ".projects[].ssh_url_to_repo"
```

Actually clone 
```shell
for repo in $(curl -s --header "PRIVATE-TOKEN: $GITLAB_PAT" https://gitlab.com/api/v4/groups/$GROUP_ID | jq -r ".projects[].ssh_url_to_repo"); do git clone $repo; done;
```

