
`act` の動作確認

```
root@cf3fc483bf9e:~# act -j hello_world
[Hello World/hello_world] 🚀  Start image=ghcr.io/catthehacker/ubuntu:act-latest
[Hello World/hello_world]   🐳  docker pull image=ghcr.io/catthehacker/ubuntu:act-latest platform= username= forcePull=false
[Hello World/hello_world]   🐳  docker create image=ghcr.io/catthehacker/ubuntu:act-latest platform= entrypoint=["/usr/bin/tail" "-f" "/dev/null"] cmd=[]
[Hello World/hello_world]   🐳  docker run image=ghcr.io/catthehacker/ubuntu:act-latest platform= entrypoint=["/usr/bin/tail" "-f" "/dev/null"] cmd=[]
[Hello World/hello_world]   🐳  docker exec cmd=[mkdir -m 0777 -p /var/run/act] user=root workdir=
[Hello World/hello_world] ⭐  Run Echo hello world
[Hello World/hello_world]   🐳  docker exec cmd=[bash --noprofile --norc -e -o pipefail /home/workflow/0] user= workdir=
| Hello World
[Hello World/hello_world]   ✅  Success - Echo hello world
```

GitHubトークンを利用したワークフローの動作確認

```
root@cf3fc483bf9e:~# act -j github_token_sample
[GitHub Token Sample/github_token_sample] 🚀  Start image=ghcr.io/catthehacker/ubuntu:act-latest
[GitHub Token Sample/github_token_sample]   🐳  docker pull image=ghcr.io/catthehacker/ubuntu:act-latest platform= username= forcePull=false
[GitHub Token Sample/github_token_sample]   🐳  docker create image=ghcr.io/catthehacker/ubuntu:act-latest platform= entrypoint=["/usr/bin/tail" "-f" "/dev/null"] cmd=[]
[GitHub Token Sample/github_token_sample]   🐳  docker run image=ghcr.io/catthehacker/ubuntu:act-latest platform= entrypoint=["/usr/bin/tail" "-f" "/dev/null"] cmd=[]
[GitHub Token Sample/github_token_sample]   🐳  docker exec cmd=[mkdir -m 0777 -p /var/run/act] user=root workdir=
[GitHub Token Sample/github_token_sample] ⭐  Run GitHub token sample
[GitHub Token Sample/github_token_sample]   🐳  docker exec cmd=[bash --noprofile --norc -e -o pipefail /home/workflow/0] user= workdir=
| refs/heads/main
[GitHub Token Sample/github_token_sample]   ✅  Success - GitHub token sample
```