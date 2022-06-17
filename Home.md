色々試したメモを残す場所。

## 参考

- [GitHub Actions: ENVをシェルスクリプトで追加するときの仕様](https://zenn.dev/kyome/articles/a89fd954c5936f)

## 雑多

- `act` で動作確認する前に、 `-l` で対象ワークフロー確認したり、 `-n` でdry-runしたりすると効率よくなりそう
- `workflow_run` の動作確認は `act` ではできないみたい…（要検証）
  - `act` で実行すると1つ目のワークフローしか動かなかったが、GitHub Actions上で試したら最後までちゃんと動いた
- `steps.<step_id>.conclusion` の動作確認は `act` ではできないみたい…（要検証）
  - `act` で実行すると中身が空になってたけど、GitHub Actions上で試したらちゃんと動いた

## `act` の動作確認

```
$ act -j hello_world
```

## GitHubトークンを利用したワークフローの動作確認
準備：
1. [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) を作る（権限はrepoを許可でOK）
1. `.secrets.sample` ファイルを複製して `.secrets` ファイルを作成し、 `GITHUB_TOKEN` に作成したトークンを設定

参考：
- [nektos/act: Run your GitHub Actions locally 🚀#github_token](https://github.com/nektos/act#github_token)

```
$ act -j github_token_sample
```

## GitHub eventを利用したワークフローを `act` で動作確認

参考：
- [nektos/act: Run your GitHub Actions locally 🚀#events](https://github.com/nektos/act#events)

```
$ act -e ./events/pull-request.json pull_request
```