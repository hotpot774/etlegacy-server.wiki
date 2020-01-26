# これは何？
ET: Legacy dedicated serverを立てるためのファイルリポジトリです。

# 何が必要？
1. Ubuntu 18.04 LTSサーバー

    VPSを借りることを推奨。どこのVPSでも、ほぼデフォルトで提供されているOSです。

2. Docker環境

    Docker CE（無料）を下記のインストラクション通りにインストールしてください。

    [Get Docker Engine - Community for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

3. 動作に必要なファイル

    - etmainディレクトリとその中に含まれるファイル

    ET: Legacyからコピーしてください。**本家ETのものではない**です。Dockerfileと同じディレクトリに保存してください。

    - pk0.pk3
    - pk1.pk3
    - pk2.pk3

    これらのpk3ファイルは、**本家ETからetmainディレクトリ内へコピー**してください。

# どう使うの？

  動作に必要なファイルをDockerfileと同じディレクトリに保存したら、README.mdに書いてある通りにBuildし、Runしてください。

  なおRunの際は、コマンドに自身のサーバーのサーバーパスワードを含めてください。あえてパスワードはDockerfile内に含めないようにしています。

# その他

  サーバー設定ファイル"etl_server.cfg"はetmainディレクトリ内にあります。