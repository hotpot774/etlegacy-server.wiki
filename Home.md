# これは何？
ET: Legacy dedicated serverを立てるためのファイルリポジトリです。

# 何が必要？
1. Ubuntu 18.04 LTSサーバー

    VPSを借りることを推奨。どこのVPSでも、ほぼデフォルトで提供されているOSです。

2. Docker環境

    Docker CE（無料）を下記のインストラクション通りにインストールしてください。

    [Get Docker Engine - Community for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

3. 動作に必要なファイル

    サーバー設定ファイル。自分のサーバー用に書き換えたものを使用してください。
    - [etl_server.cfg](https://github.com/etlegacy/etlegacy/blob/master/misc/etmain/etl_server.cfg)

    下記のpk3ファイルは、本家ETに含まれているファイルをコピーしてください。
    - pk0.pk3
    - pk1.pk3
    - pk2.pk3

   これらをDockerfileと同じディレクトリに保存してください。

# どう使うの？

  動作に必要なファイルをDockerfileと同じディレクトリに保存したら、README.mdに書いてある通りにBuildし、Runしてください。

  なおRunの際は、コマンドに自身のサーバーのサーバーパスワードを含めてください。Dockerfileやシェルスクリプトには含めないようにしています。
