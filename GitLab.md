# Gitlab

## API

### Get file

Get blob_id
https://docs.gitlab.com/ee/api/repository_files.html
```shell
curl --silent --header "PRIVATE-TOKEN: <PAT>" "https://gitlab.com/api/v4/projects/<PROJECT-ID>/repository/files/README.md?ref=<BRANCH>" | jq -r .blob_id
```

Get content
https://docs.gitlab.com/ee/api/repositories.html#get-a-blob-from-repository
```shell
curl --header "PRIVATE-TOKEN: <PAT>" "https://gitlab.com/api/v4/projects/<PROJECT-ID>/repository/blobs/<BLOB_ID>/raw"
```

## CI
[https://docs.gitlab.com/ee/ci/caching/#how-archiving-and-extracting-works Cache introduction]

## Workflow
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
From SO https://stackoverflow.com/questions/29099456/how-to-clone-all-projects-of-a-group-at-once-in-gitlab

#### adroste/gitlab-clone-group
https://github.com/adroste/gitlab-clone-group

Clone on the current directory:
- including subgroups
- preserving structure
```shell
cd /tmp
mkdir test
curl https://raw.githubusercontent.com/adroste/gitlab-clone-group/main/gitlab-clone-group.py --output gitlab-clone-group.py
chmod +x gitlab-clone-group.py
export GITLAB_PAT=<TOKEN>
export GITLAB_GROUP_ID=<GROUP_ID>
./gitlab-clone-group.py --token $GITLAB_PAT $GITLAB_GROUP_ID .
```

####

https://docs.gitlab.com/ee/api/groups.html

List repositories that will be cloned
```shell
curl --silent --header "PRIVATE-TOKEN: glpat-yy6PcUq65EkJMEPHiT-y" https://gitlab.com/api/v4/groups/7618168/projects\?include_subgroups\=true\&archived\=false\&per_page\=1000\&page=3  \
 jq -r ".[].ssh_url_to_repo"
```

With subgroups (does not work)
```shell
curl --silent --header "PRIVATE-TOKEN: $GITLAB_PAT" https://gitlab.com/api/v4/groups/$GROUP_ID\?include_subgroups\=true \
 | jq -r ".projects[].ssh_url_to_repo"
```

Actually clone 
```shell
for repo in $(curl -s --header "PRIVATE-TOKEN: $GITLAB_PAT" https://gitlab.com/api/v4/groups/$GROUP_ID | jq -r ".projects[].ssh_url_to_repo";  do git clone $repo; 
done;
```

## Gitlabber
To clone whole group trees

No longer maintained (2021)
https://github.com/ezbz/gitlabber

Clone repo (dry-run)
```shell
gitlabber --token <TOKEN> --method ssh --archived exclude --url https://gitlab.com/<GROUP-ID> --print 
```