# これは何？
ET: Legacy dedicated serverを立てるためのファイルリポジトリです。

# 何が必要？
1. Ubuntu 18.04 LTSサーバー

    VPSを提供をしている会社なら、まず提供されているOSです。

2. Docker環境

    Docker CE（無料）を下記のインストラクション通りにインストールしてください。

    [Get Docker Engine - Community for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

3. 動作に必要なファイル

    勝手に他人様のファイルをコピーしてこのリポジトリに登録できないので、下記のファイルは自身で集めてください。

    pk[0-2].pk3は本家ETに含まれているファイルをコピーしてきてください。

    - [etl_server.cfg](https://github.com/etlegacy/etlegacy/blob/master/misc/etmain/etl_server.cfg)
    - pk0.pk3
    - pk1.pk3
    - pk2.pk3

# どう使うの？

  動作に必要なファイルをDockerfileと同じディレクトリに保存したら、README.mdに書いてある通りにBuildし、Runしてください。

  なお、Runの際はコマンドに任意のサーバーパスワードを含めてください。

# TODO
  - g_passwordの設定しか対応していない。他のパスワード情報にも対応できるようにcinfo.shとRunコマンドを修正する。
  - 現状、ET: Legacy 2.76のみにしか対応していない。バージョンアップしたときもダウンロードURLを追うようにDockerfileを修正する。