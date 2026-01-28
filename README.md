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

#### 途中のステップから実行する場合

何らかの理由でplaybookの実行が途中で止まった場合や、特定のタスクから再開したい場合は、`--start-at-task`オプションを使用できます：

```bash
# 特定のタスクから開始する例
ansible-playbook playbooks/install-ros2-humble.yml --start-at-task="Update apt repository caches after setting up repositories"

# または
ansible-playbook playbooks/install-ros2-jazzy.yml --start-at-task="Install ROS 2 Base"
```

利用可能なタスク名を確認するには、`--list-tasks`オプションを使用してください：

```bash
ansible-playbook playbooks/install-ros2-humble.yml --list-tasks
```

**主要なタスク名:**
- `Set locale`
- `Install software-properties-common`
- `Add Ubuntu Universe repository`
- `Update apt and install curl`
- `Get ROS_APT_SOURCE_VERSION and download ros2-apt-source package`
- `Install ros2-apt-source package`
- `Update apt repository caches after setting up repositories`
- `Ensure system is up to date`
- `Install ROS 2 Base`
- `Set up environment`

## 対応OS

- **ROS2 Humble**: Ubuntu 22.04 (Jammy)
- **ROS2 Jazzy**: Ubuntu 24.04 (Noble)

## インストールされるパッケージ

- ROS2 Base（基本パッケージ）
- 必要な依存関係とシステムパッケージ

## 実行後の確認

インストール完了後、ターゲットマシンで以下のコマンドでROS2が正常にインストールされているか確認できます：

```bash
source /opt/ros/humble/setup.bash  # または jazzy
ros2 --help
```

**注意**: このplaybookはROS2 Baseパッケージのみをインストールします。追加のパッケージ（Desktop、開発ツールなど）が必要な場合は、手動でインストールしてください：

```bash
# ROS2 Desktopパッケージをインストールする場合
sudo apt install ros-humble-desktop  # または ros-jazzy-desktop

# 開発ツールをインストールする場合
sudo apt install python3-colcon-common-extensions python3-rosdep python3-vcstool
```

## 注意事項

- ターゲットマシンにsudo権限が必要です
- インターネット接続が必要です
- このplaybookはROS2 Baseパッケージのみをインストールします
- パスワード認証を使用する場合は`sshpass`のインストールが必要です
- パスワードをインベントリファイルに平文で保存するのはセキュリティ上推奨されません。本番環境では以下の方法を検討してください：
  - Ansible Vault を使用してパスワードを暗号化
  - SSH鍵認証の使用
  - 環境変数での設定

## 参考資料

このplaybookは以下のROS2公式ドキュメントを参考に作成されています：

- **ROS2 Humble**: [Ubuntu (deb packages) — ROS 2 Documentation: Humble documentation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)
- **ROS2 Jazzy**: [Ubuntu (deb packages) — ROS 2 Documentation: Jazzy documentation](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debians.html)