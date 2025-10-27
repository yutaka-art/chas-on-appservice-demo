# chas-on-appservice-demo
Azure Chaos StudioでApp Serviceに対して障害を引き起こすデモ

以下のようなApp Serviceで構築されたWebアプリケーションに対して、
障害発生を引き起こす

![image.png](images/-000.png)

# 0. 前提事項
- 有効なAzureサブスクリプションを保持していること

# 1. Azure リソースの作成
```
az group create --name <your-resource-group> --location japaneast

az deployment group create `
--resource-group <your-resource-group> `
--template-file deploy/main.bicep `
--parameters envFullName='<your-full-name>'
```

![image.png](images/000.png)

# 2. Azure Chaos Studio の作成
Chaos Studioで対象のコンポーネントを有効化し実験を作成する。

## 2.1 対象のApp Serviceの有効化

- Chaos Studio を検索

![image.png](images/001.png)

- 対象 より [#1]で作成した App Service を指定し、ターゲットを有効にするボタンをクリックする

![image.png](images/002.png)

- 確認と有効化をクリック

![image.png](images/003.png)

- 有効にするをクリック

![image.png](images/004.png)

- 有効になっていることを確認する

![image.png](images/005.png)


## 2.2 実験の作成

- 実験を選択し、新しん実験をクリックする

![image.png](images/006.png)

- 基本情報

![image.png](images/007.png)

|要素|値|備考|
|--|--|--|
|サブスクリプション|自身のサブスクリプション|―|
|リソースグループ|[#1]で作成したリソースグループ|―|
|名前|cha-appservice-demo|任意の名称でOK|
|リージョン|Japan East|[#1]で作成したリソースグループで指定したリージョン|

- アクセス許可

![image.png](images/008.png)

|要素|値|備考|
|--|--|--|
|マネージドID|システム割り当てID|―|
|実験のアクセス許可|Azure組み込みロールを使用する|―|

- 実験デザイナー

  - アクションの追加を選択

![image.png](images/009.png)

  - 値を指定

  - フォールトの詳細

![image.png](images/010.png)

  - 値を指定

  - ターゲットリソース

![image.png](images/011.png)

  - 値を指定し、追加をクリック

|要素|値|備考|
|--|--|--|
|ステップ|Step 1|デフォルトのままでOK|
|分岐|Branch 1|デフォルトのままでOK|
|アクションの追加>フォールトの詳細>フォールト|Stop App Service|―|
|アクションの追加>フォールトの詳細>パラメータ|5|Duration(minutes)|5分障害が起きるイメージ|
|アクションの追加>ターゲットリソース>ターゲットリソースの選択|リストから手動で選択する|asp-app-testing-demo|―|

- 確認して作成

![image.png](images/012.png)

- カオス実験が作成されていることを確認する

![image.png](images/013.png)

- 念の為、App ServiceにChaos Studioの権限が割り当たっていることを確認する

![image.png](images/014.png)

# 3. Azure Chaos Studio で実験の実行
[#2]で作成した実験を実行する

- 開始をクリックする

![image.png](images/015.png)

- しばらくすると実験が開始される

![image.png](images/016.png)

> [!IMPORTANT]
> この例だと、10:39:30 から 5分間の間で障害発生をシミュレートしている

- App Serviceのエンドポイントに接続する

![image.png](images/017.png)

> [!NOTE]
> 障害が発生し、App Serviceが停止していることが確認できる

- 実験が自然に完了する

![image.png](images/018.png)

- ふたたび、App Serviceのエンドポイントに接続する

![image.png](images/019.png)

> [!NOTE]
> 障害が回復し、App Serviceへの接続が確認できる
