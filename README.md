# ROS2 Ansible Playbooks

このプロジェクトは、AnsibleでROS2をターゲットマシンにインストールするためのplaybookです。

## 構成

```
.
├── ansible.cfg          # Ansible設定ファイル
├── inventory/
│   └── hosts           # インベントリファイル
├── playbooks/
│   ├── install-ros2-humble.yml  # ROS2 Humble用playbook
│   └── install-ros2-jazzy.yml   # ROS2 Jazzy用playbook
└── README.md
```

## 使用方法

### 1. インベントリファイルの設定

`inventory/hosts` ファイルを編集して、ターゲットマシンの情報を設定してください：

#### SSH鍵認証を使用する場合：
```ini
[ros2_targets]
192.168.1.100
robot-pc.local

[ros2_targets:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

#### パスワード認証を使用する場合：
```ini
[ros2_targets]
192.168.1.100
robot-pc.local

[ros2_targets:vars]
ansible_user=ubuntu
ansible_ssh_pass=your_password_here
ansible_become_pass=your_sudo_password_here
```

#### 混在する場合（ホスト別に設定）：
```ini
[ros2_targets]
192.168.1.100 ansible_ssh_private_key_file=~/.ssh/id_rsa
192.168.1.101 ansible_ssh_pass=password123 ansible_become_pass=sudo123

[ros2_targets:vars]
ansible_user=ubuntu
```

詳細な設定例は `inventory/hosts.example` を参照してください。

### 2. 認証方法の確認

#### SSH鍵認証の場合：
```bash
ssh ubuntu@192.168.1.100
```

#### パスワード認証の場合：
```bash
ssh ubuntu@192.168.1.100
# パスワードを入力
```

### 3. sshpassのインストール（パスワード認証使用時）

パスワード認証を使用する場合は、`sshpass`をインストールしてください：

```bash
# Ubuntu/Debian
sudo apt install sshpass

# CentOS/RHEL
sudo yum install sshpass

# macOS
brew install hudochenkov/sshpass/sshpass
```

### 4. Playbookの実行

#### ROS2 Humbleのインストール（Ubuntu 22.04対応）

```bash
ansible-playbook playbooks/install-ros2-humble.yml
```

#### ROS2 Jazzyのインストール（Ubuntu 24.04対応）

```bash
ansible-playbook playbooks/install-ros2-jazzy.yml
```

## 対応OS

- **ROS2 Humble**: Ubuntu 22.04 (Jammy)
- **ROS2 Jazzy**: Ubuntu 24.04 (Noble)

## インストールされるパッケージ

- ROS2 Desktop（フルインストール）
- FastRTPS および CycloneDX RMW実装
- colcon（ビルドツール）
- rosdep（依存関係管理）
- vcstool（バージョン管理ツール）

## 実行後の確認

インストール完了後、ターゲットマシンで以下のコマンドでROS2が正常にインストールされているか確認できます：

```bash
source /opt/ros/humble/setup.bash  # または jazzy
ros2 --help
```

## 注意事項

- ターゲットマシンにsudo権限が必要です
- インターネット接続が必要です
- 初回実行時はrosdepの初期化に時間がかかる場合があります
- パスワード認証を使用する場合は`sshpass`のインストールが必要です
- パスワードをインベントリファイルに平文で保存するのはセキュリティ上推奨されません。本番環境では以下の方法を検討してください：
  - Ansible Vault を使用してパスワードを暗号化
  - SSH鍵認証の使用
  - 環境変数での設定