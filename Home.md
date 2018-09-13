## 雑多なメモ

1. Arukas (https://arukas.io) にアカウントを登録
2. Dockerhub (https://hub.docker.com/) にアカウントを作成
3. Dockerhub に yuu341/sayuton のリポジトリを登録して、Dockerfile が自動ビルドされるようにする
4. CircleCI (https://circleci.com) にアカウントを作成
5. テスト類が通ったら Arukas で yuu341/sayuton のイメージを起動するシナリオを登録

### 1. Arukas (https://arukas.io) にアカウントを登録
1. https://arukas.io にアクセスし、右上の「新規登録」をクリック
2. ユーザ名、メールアドレス、パスワードを入力し、「〜に同意する」のチェックをつけ、「新規登録予約」をクリック
3. 「アカウント登録の予約を受け付けました。アカウント登録の準備が整い次第、別途ご案内をメールでお知らせいたします。」のメッセージが出たらメール来るの待つ
4. 仮登録のメールに書いてあるリンクを開いてログインし、プロフィールの入力をする。


### 2. Dockerhub (https://hub.docker.com/) にアカウントを作成
1. https://hub.docker.com/ にアクセスし、画面右側にある "choose  a Docker ID" に自分が使用したい DockerID を入れる。僕は github と同じ habuka036 にしたけど
2. Email address と choose a password も適宜入力し、" I agree to 〜 " な項目にチェックを入れる
3. 「私はロボットではありません」をチェックしてCAPCHAをやって、Sign Up をクリックする
4. 確認メールが来るので、"Confirm your email"をクリックする
5. 前述で設定した内容でログインする

### 3. Dockerhub に yuu341/sayuton のリポジトリを登録して、Dockerfile が自動ビルドされるようにする
1. 右上のメニューの「Create ▼」をクリックし、「Create Automated Build」を選択する
2. 「Create Auto-build Github」をクリックする
3. 画面左側の「Users/Organizations」から yuu341 を選択し、右側のリポジトリ一覧から sayuton を選択する
4. Short Description にテキトーな値を入力する
![image](https://user-images.githubusercontent.com/369315/45463285-7860be80-b746-11e8-9a55-0eced8b1ba87.png)
5. Build Settings を開き、以下のように設定を変更し、Save Changesをクリックする
![image](https://user-images.githubusercontent.com/369315/45463375-d68da180-b746-11e8-9066-2850a2a3de11.png)
6. それぞれ↑のTriggerをクリックする。(一発目はアクションしないので)
7. Build Detailsを開いて以下のようになっていることを確認する。(あとは寝て待つ)
![image](https://user-images.githubusercontent.com/369315/45463447-28cec280-b747-11e8-93a3-d5f78383759d.png)


### 4. CircleCI (https://circleci.com) にアカウントを作成
1. Sign Upをクリック
2. Sign Up with GitHub をクリック
3. Authorize CircleCIの画面の内容で問題なければ Authorize circleciをクリックする

### 5. テスト類が通ったら Arukas で yuu341/sayuton のイメージを起動するシナリオを登録
