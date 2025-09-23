
1. **概要**

Akamai Cloud Manager を使って、まず VPC（仮想プライベートクラウド）を作成し、その後 Marketplace から WordPress を自動構成済みの Compute インスタンスとして展開します。


2. **VPCの作成**

### **ステップ 1：Cloud Manager にログイン**

- Akamai Cloudの [Cloud Manager ](https://login.linode.com/login)にログイン

[https://login.linode.com/](https://login.linode.com/login)[login](https://login.linode.com/login)

![Enter image alt description](Images/UNo_Image_1.jpeg)

### **ステップ 2：VPCの設定**

サイドバーの「NETWORKING」→「VPC」を選択

![Enter image alt description](Images/kyd_Image_2.jpeg)

1. 「**Create VPC**」を選択し、入力フォームを開く

![Enter image alt description](Images/SxU_Image_3.png)

### **VPCの設定**

- **リージョン（Region）**：VPC を配置するデータセンター、**JP, Tokyo 3 (jp-tyo-3) **を選択（VPC は単一リージョンで動作します） 

- **VPC ラベル（VPC Label）**：「**WP-VPC**」を入力。VPC の識別子として使う英数字およびハイフンを含む文字列を設定。用途がわかる名前にするとわかりやすいです 

![Enter image alt description](Images/EmB_Image_4.png)

### **サブネットの設定**

- **サブネットラベル**：「**WP-SUB**」を設定。サブネットの用途がわかる様に一意のラベル

- **IP アドレス範囲**：プライベート IPV4 空間を設定（デフォルト：**10.0.0.0/24**）

![Enter image alt description](Images/qKq_Image_5.png)

### **VPC の作成実行**

すべての入力後、「**Create VPC**」ボタンをクリック \
作成後は VPC の詳細ページに遷移し、編集やサブネット管理ができます  。

![Enter image alt description](Images/JFA_Image_6.png)


## ## 
- **インスタンスの作成（Marketplace → WordPress）**

## **ステップ ****3：Wordpressインスタンスの作成**

サイドバーの「COMPUTE」→「Marketplace」を選択

![Enter image alt description](Images/H6A_Image_7.jpeg)

Select an Appで検索フォームで「WordPress」を検索、項目の「WordPress」を選択

![Enter image alt description](Images/gXf_Image_8.jpeg)

ページ下部にWordPress Setup入力フォームが出現する。

![Enter image alt description](Images/Ek7_Image_9.jpeg)

1. **メールアドレス入力** → Let’s Encrypt 証明書用に入力 \
**user@domain.tld**** **など適当なメールアドレスを入力

2. **スタック選択** → 「**LAMP」**を選択

3. **サイトタイトル** → 好きなタイトルを入力「My Blog」など*

4. **Wordpress admin username(****管理者ユーザー名)** → 「**admin**」を入力*

5. **Wordpress database user ( ****DBユーザー) **→「**wordpress**」を入力*

6. **Wordpress database name (****DB 名** ) → 「**wordpress**」を入力*

7. **Limited sudo use** → 「**wpuse**r」を入力（SSH 用作業アカウント、*大文字、スペース、特殊文字は使用しないでください。**

*必要に応じて変更

8. **Advanced Options** → 変更しない

![Enter image alt description](Images/xF1_Image_10.png)

2. **Instance 設定**

## **Region：**

- **VPC****を作成した**リージョンを選択→**JP, Tokyo 3 (jp-tyo-3) **を選択

![Enter image alt description](Images/D8K_Image_11.png)

## **Select an Image：**

- **Ubuntu 24.04 LTS**を選択

## **Linode Plan**：

-  **Dedicated 4 GB** を選択

## **Details：**

- **変更しない**

### **Security**

- Root Password(Rootユーザのパスワード)を設定 \
Strengthが**Good**になるように各自で設定　（例：Cloudday2025!）

- 注意：指定したパスワードは次のステップで利用するので忘れないようにしてください）

### **SSH Keys**

- 変更しない

### **Disk Encryption**

- 変更しない

**VPC**

- **Assign VPC : VPC設定で作成したVPCを指定**

**「WP-VPC」**

- **Subnet :VPC設定で作成したSubnetを指定**

**「WP-SUB」**

1. **Auto-assign a VPC IPv4 address for this Linode in the VPC** をチェック

2. **Assign a public IPv4 address for this Linode** をチェック

**Firewall**

11. 「**Create Firewall**」を選択

- Label：**WP-FW**

- Default Inbound Policy：**Drop**（許可されていない通信は遮断）

- Default Outbound Policy：**Accept**（送信は許可）

- その他は変更しない

![Enter image alt description](Images/mjo_Image_12.jpeg)

**VLAN**

- 変更しない

**Add User Data**

- 変更しない

**Additional Options**

- 変更しない

## **Add-ons**

- 変更しない

### **ステップ 4：インスタンスの生成**

「**Create Linode**」ボタンでインスタンス生成開始。 \
起動完了後に自動で WordPress のセットアップが進みます

![Enter image alt description](Images/8u5_Image_13.jpeg)

### **ステップ 4：****起動確認**

「**PROVISIONING**」→「**RUNNING**」に変わるまで確認

![Enter image alt description](Images/Qor_Image_14.jpeg)

画面右上の「**･･･**」を選択

![Enter image alt description](Images/1Qq_Image_15.jpeg)

「Lanch LISH Console」を選択し、インスタンスのコンソールへLISHを使ってアクセス

![Enter image alt description](Images/SqO_Image_16.jpeg)

コンソール画面が立ち上がり、アプリケーションのインストール、起動状況の確認ができます

### *****

### アプリケーションのインストール起動まで時間がかかるのでその間にFirewallの設定を実施** \
ステップ 5：****Firewall ルールの追加**

1. サイドバーの「**NETWORKING**」→「**Firewalls**」を選択

![Enter image alt description](Images/hRY_Image_17.jpeg)

2. で作成した Firewall「**WP-FW**」 を選択し、「**Rules**」タブを開き、「**Add An Inbound Rule**」をクリック

![Enter image alt description](Images/TxV_Image_18.jpeg)

![Enter image alt description](Images/NRc_Image_19.jpeg)

3. **ルールの追加:Add an Inbound Rule**

- HTTP(80)の追加

- Preset : HTTP

- Protocol: TCP

- Port: HTTP(80),

- Source = All IPv4, All IPv6

- Action:Acceptを選択

- 「**Add Rule**」をクリック

![Enter image alt description](Images/Rms_Image_20.jpeg)

同様にその他（HTTPS,SSH）の設定を追加

- HTTPS（443）の追加

- Preset : HTTPS

- Protocol: TCP

- Port: HTTPS(443)

- Source : All IPv4, All IPv6

- Action: Acceptを選択

- SSH（22）の追加（**オプション**）

- Preset : SSH

- Protocol: TCP

- Port: SSH(22)

- Source : 自分のIP(Option) \
（https://whatismyip.akamai.com/などで検索）

- Action: Acceptを選択

![Enter image alt description](Images/vZu_Image_21.jpeg)

### **ステップ 5：デプロイ後の確認**

コンソール上でログインし確認

- **ユーザ名「root」**

- **パスワード　：インスタンス作成で入力したrootのパスワードを入力**

![Enter image alt description](Images/Src_Image_22.jpeg)

![Enter image alt description](Images/HzA_Image_23.jpeg)

- ブラウザで** http://IPアドレス **でアクセス（IPアドレスのためHTTPでアクセス）

![Enter image alt description](Images/gac_Image_24.jpeg)

### **オプション（Wordpress内のリンクの編集）**

```
# /var/www/html/wp-config.php
define('WP_HOME','http://<サーバのIPアドレス>');
define('WP_SITEURL','http://<サーバのIPアドレス>');
```
### **ステップ 6：****リソースの削除**

サイドバーの「**COMPUTE**」→「**Linode**」を選択

![Enter image alt description](Images/2NR_Image_25.jpeg)

インスタンス一覧から今回作成したインスタンスの右端の「･･･」をクリックし、「Delete」を選択

![Enter image alt description](Images/a3c_Image_26.jpeg)

インスタンス削除の確認画面が出るので、インスタンス名を入力し「Delete」をクリック

![Enter image alt description](Images/SMI_Image_27.jpeg)
