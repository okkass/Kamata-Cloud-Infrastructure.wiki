## 1. 共通設定 (変数)
スクリプトを実行する前に、環境に合わせて以下の変数を設定してください。

```bash
# --- 変更するべき変数 ---
LV_PATH="/dev/pve/iscsi_share_vol" # 2.1 で作成したLVのパス
BACKSTORE_NAME="disk1"             # targetcli内の管理名
TARGET_IP="192.168.3.40"           # ★ ターゲット側のIPアドレス
TARGET_IQN="iqn.2003-01.org.linux-iscsi.pve02:disk1" # 自分で決めるターゲットIQN
CLIENT_IQN="iqn.2004-10.com.ubuntu:01:688cf580e02f" # 3.2 で確認したクライアントのIQN
```

## 2. iSCSIターゲット (サーバー側) の設定
iSCSIターゲットとして動作させたいホスト（`$TARGET_IP` のホスト）で実行します。

### 2.1. 共有LVの作成
`local-lvm` (`pve/data`) プールから、iSCSIで共有するLogical Volumeを作成します。
```bash
# 100GBのLVを 'iscsi_share_vol' という名前で作成
lvcreate -V 100G -T pve/data -n iscsi_share_vol
```

### 2.2. iSCSIターゲットソフトのインストール

```bash
apt update
apt install targetcli-fb
```

### 2.3. targetcliによるターゲット設定
`targetcli` コマンドを非対話型で実行し、iSCSIターゲットを構成します。

```bash
# バックストアの作成
sudo targetcli "backstores/block create name=$BACKSTORE_NAME dev=$LV_PATH"

# iSCSIターゲット(IQN)の作成
sudo targetcli "iscsi/ create $TARGET_IQN"

# LUNの作成 (ターゲットとバックストアの紐付け)
sudo targetcli "iscsi/$TARGET_IQN/tpg1/luns create /backstores/block/$BACKSTORE_NAME"

# ACLの設定 (クライアントIQNの登録)
sudo targetcli "iscsi/$TARGET_IQN/tpg1/acls create $CLIENT_IQN"

# 設定の保存
sudo targetcli "saveconfig"
```

## 3. iSCSIイニシエータ (クライアント側) の設定
iSCSIストレージを利用したいノード（$CLIENT_IQN のホスト）で実行します。

### 3.1. 必要なパッケージのインストール

```bash
sudo apt update
sudo apt install open-iscsi
```

### 3.2. クライアント側のIQN確認 (任意)
`$CLIENT_IQN` 変数に設定する値を確認します。（`InitiatorName=` の行）

```bash
sudo cat /etc/iscsi/initiatorname.iscsi
```

### 3.3. ターゲットの検知
ターゲットサーバーに接続し、利用可能なiSCSIターゲット（IQN）を検索します。

```bash
sudo iscsiadm -m discovery -t sendtargets -p $TARGET_IP
```

### 3.4. ターゲットにログイン
検知したターゲットにログインし、OSにブロックデバイスとして認識させます。

```bash
sudo iscsiadm -m node --targetname $TARGET_IQN --login
```

### 3.5. 接続確認
OSが新しいディスクを認識したか確認します。`lsblk` の結果に新しいディスク（`sdX`など）が表示されていれば成功です。

```bash
sudo dmesg | tail
sudo lsblk
```