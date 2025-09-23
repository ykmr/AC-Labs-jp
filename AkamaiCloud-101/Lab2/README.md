# **概要**

Akamai Cloud Manager を使って、まず VPC（仮想プライベートクラウド）を作成し、その後 Marketplace から WordPress を自動構成済みの Compute インスタンスとして展開します。

# **VPCの作成**
   
## **Cloud Manager にログイン**

   - Akamai Cloudの [Cloud Manager ](https://login.linode.com/login)にログイン
     
[https://login.linode.com/](https://login.linode.com/login)[login](https://login.linode.com/login)

![Enter image alt description](Images/8Ao_Image_1.jpeg)
## **VPC設定に移動**
      
   
サイドバーの「NETWORKING」→「VPC」を選択

![Enter image alt description](Images/TP4_Image_2.jpeg)

「**Create VPC**」を選択し、入力フォームを開く

![Enter image alt description](Images/4QD_Image_3.png)
  
## **VPCを設定**

### VPC
      
- **リージョン（Region）**：VPC を配置するデータセンター、 JP, Tokyo 3 (jp-tyo-3) を選択（VPC は単一リージョンで動作します）

- **VPC ラベル（VPC Label）**：「**WP-VPC**」を入力。VPC の識別子として使う英数字およびハイフンを含む文字列を設定。用途がわかる名前にするとわかりやすいです 

![Enter image alt description](Images/58A_Image_4.png)

### **Subnet**

- **サブネットラベル**：「**WP-SUB**」を設定。サブネットの用途がわかる様に一意のラベル

- **IP アドレス範囲**：プライベート IPV4 空間を設定（デフォルト：**10.0.0.0/24**）

![Enter image alt description](Images/Q26_Image_5.png)

## **VPC の作成実行**
すべての入力後、「**Create VPC**」ボタンをクリック \
作成後は VPC の詳細ページに遷移し、編集やサブネット管理ができます  。

![Enter image alt description](Images/MYX_Image_6.png)


# **インスタンスの作成（Marketplace → WordPress）**

## **Wordpressインスタンスの作成**

サイドバーの「COMPUTE」→「Marketplace」を選択

![Enter image alt description](Images/elY_Image_7.jpeg)

## **MarketplaceでWordPress の選択**

Select an Appで検索フォームで「WordPress」を検索、項目の「WordPress」を選択

![Enter image alt description](Images/4O4_Image_8.jpeg)

ページ下部にWordPress Setup入力フォームが出現する。

![Enter image alt description](Images/4Fr_Image_9.jpeg)

### **Wordpress**
- **メールアドレス入力** → Let’s Encrypt 証明書用に入力 \
**user@domain.tld** など適当なメールアドレスを入力

- スタック選択  → 「**LAMP**」を選択

- サイトタイトル ** → 好きなタイトルを入力「My Blog」など*

- Wordpress admin username(管理者ユーザー名) → 「**admin**」を入力*

- Wordpress database user (DBユーザー)  →「**wordpress**」を入力*

- Wordpress database name (DB 名 )  → 「**wordpress**」を入力*

- **Limited sudo use** → 「**wpuse**r」を入力（SSH 用作業アカウント、*大文字、スペース、特殊文字は使用しないでください。**

*必要に応じて変更

- **Advanced Options** → 変更しない

![Enter image alt description](Images/OgM_Image_10.png)

- **Instance 設定の入力**

### **Region：**

- **VPC**を作成したリージョンを選択→ **JP, Tokyo 3 (jp-tyo-3) **を選択

![Enter image alt description](Images/Yxj_Image_11.jpeg)

### **Select an Image：**

- **Ubuntu 24.04 LTS**を選択

### **Linode Plan**：

-  **Dedicated 4 GB** を選択

### **Details：**

- **変更しない**

### **Security**

- Root Password(Rootユーザのパスワード)を設定 \
Strengthが**Good**になるように各自で設定　（例：Cloudday-2025!）

**注意：指定したパスワードは次のステップで利用するので忘れないようにしてください）**

### **SSH Keys**

- 変更しない

### **Disk Encryption**

- 変更しない

### **VPC**

- **Assign VPC : VPC設定で作成したVPCを指定**

「**WP-VPC**」

- **Subnet :VPC設定で作成したSubnetを指定**

「**WP-SUB**」

- **Auto-assign a VPC IPv4 address for this Linode in the VPC** をチェック

- **Assign a public IPv4 address for this Linode** をチェック

**Firewall**

- 「**Create Firewall**」を選択

    - Label：**WP-FW**

    - Default Inbound Policy：**Drop**（許可されていない通信は遮断）

    - Default Outbound Policy：**Accept**（送信は許可）

    - その他は変更しない

![Enter image alt description](Images/kn9_Image_12.jpeg)

**VLAN**

- 変更しない

**Add User Data**

- 変更しない

**Additional Options**

- 変更しない

**Add-ons**

- 変更しない

- **インスタンスの生成**

「**Create Linode**」ボタンでインスタンス生成開始。 \
起動完了後に自動で WordPress のセットアップが進みます

![Enter image alt description](Images/5jQ_Image_13.jpeg)

# **インスタンスの起動確認**

-「**PROVISIONING**」→「**RUNNING**」に変わるまで確認

![Enter image alt description](Images/nei_Image_14.jpeg)

- 画面右上の「**･･･**」を選択

![Enter image alt description](Images/apE_Image_15.jpeg)

- 「Lanch LISH Console」を選択し、インスタンスのコンソールへLISHを使ってアクセス

![Enter image alt description](Images/KYh_Image_16.jpeg)

- コンソール画面が立ち上がり、アプリケーションのインストール、起動状況の確認ができます

![Enter image alt description](Images/yVT_Image_17.png)

- アプリケーションのインストール起動まで時間がかかるのでその間にFirewallの設定を実施


#  **Firewallの設定**

##  **Firewall ルールの追加**

- サイドバーの「**NETWORKING**」→「**Firewalls**」を選択

![Enter image alt description](Images/2oM_Image_18.jpeg)

- 作成した Firewall「**WP-FW**」 を選択し、「**Rules**」タブを開き、「**Add An Inbound Rule**」をクリック

![Enter image alt description](Images/NKk_Image_19.jpeg)

![Enter image alt description](Images/RK6_Image_20.jpeg)

## **ルールの追加:Add an Inbound Rule**

- HTTP(80)の追加
    - Preset : HTTP
    - Protocol: TCP
    - Port: HTTP(80)
    - Source = All IPv4, All IPv6
    - Action:Acceptを選択
    - 「**Add Rule**」をクリック

![Enter image alt description](Images/TQ6_Image_21.jpeg)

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
    - Source : 自分のIP\
（https://whatismyip.akamai.com/ などで検索）
    - Action: Acceptを選択

### 「Save Changes」で保存　(忘れない！)

![Enter image alt description](Images/YDF_Image_22.jpeg)

# **Wordpressの確認**

##  **デプロイ後の確認**

インスタンスのインストール、設定が完了するとコンソール上でログインし確認

（コンソール画面でリターンキーでLog inプロンプトを出力させる）

- **ユーザ名「root」**

- **パスワード　：インスタンス作成で入力したrootのパスワードを入力**

![Enter image alt description](Images/Yeh_Image_23.jpeg)

![Enter image alt description](Images/JiL_Image_24.jpeg)

- ブラウザで** http://IPアドレス **でアクセス（IPアドレスのためHTTPでアクセス）

![Enter image alt description](Images/DEd_Image_25.jpeg)


# **オプション: Linuxの操作に慣れてる方（Wordpress内のリンクの編集）**
## Wordpress内のリンクの変数
- エディタ（viやnano）で下記ファイルを編集（追加）
```
#/var/www/????.ip.linodeusercontent.com/public_html/wp-config.php

define('WP_HOME','http://<サーバのIPアドレス>');
define('WP_SITEURL','http://<サーバのIPアドレス>');
```
**または、データベースを直接修正**

```
# bash

IP=$(curl -s whatismyip.akamai.com); mysql -u root -p'wordpress' -D wordpress -e "UPDATE wp_options SET option_value='http://$IP' WHERE option_name IN ('siteurl','home');" 
```
Wordpress Adminユーザのクレデンシャル情報を確認

```
# bash

cat /home/wpuser/.credentials
```
もし、.credentialsファイルがなかった場合はDBを直接修正しパスワードの変更を行う。

```
# Bash

mysql -u root -p'wordpress' -D wordpress -e "UPDATE wp_users SET user_pass=MD5('新しいパスワード') WHERE user_login='admin';" 
```

ブラウザで 　https://<サーバのIPアドレス>]/wp-admin/ にアクセスして WordPress 管理画面にログイン。

Username or Email Address: admin

Password: 上記で取得したパスワード情報


# **リソースの削除**

最後に今回作成したインスタンスを削除します。

## サイドバーの「**COMPUTE**」→「**Linode**」を選択

![Enter image alt description](Images/VjP_Image_26.jpeg)

- インスタンス一覧から今回作成したインスタンスの右端の「･･･」をクリックし、「Delete」を選択

![Enter image alt description](Images/QWM_Image_27.jpeg)

- インスタンス削除の確認画面が出るので、インスタンス名を入力し「Delete」をクリック

![Enter image alt description](Images/tFC_Image_28.jpeg)
