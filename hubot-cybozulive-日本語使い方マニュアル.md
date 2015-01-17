# これは何？
[サイボウズLive](https://cybozulive.com/login)　というグループウェアのチャットで、[Hubot](https://hubot.github.com/)を使うためのアダプターです。

# 使い方

## 登録
1. まず Hubot 用のアカウントをサイボウズLiveを新規に作成してください。

2. [サイボウズLive デベロッパー登録](https://developer.cybozulive.com/apps/top)に行ってデベロッパー登録してください。

3. 「アプリケーションを登録する」を押して、アプリケーション名等を設定してください。また次2つの項目は必ず説明通りに入力してください。

 *アプリケーションの種類 : クライアント *   
 *アクセスレベル : レベルZ *

4. ここからはLinux上のシェルでの操作になります。`hubot-cybozulive`をインストールしましょう。hubotが入っているパスで下のコマンドを実行してください。
  ```sh
npm install hubot-cybozulive --save
  ```

5. 次の5つの環境変数を設定してください。この変数はアダプタ内で使われます。
  ```sh
export HUBOT_CYBOZU_USERNAME=hoge@foober.com    # 新規に作成したサイボウズLiveのアカウント名
export HUBOT_CYBOZU_PASSWORD=qwert123           # 新規に作成したサイボウズLiveのアカウントパスワード
export HUBOT_CYBOZU_KEY=abcdef123456789abcdef123456789abcdef123 # ソフトウェア登録時にもらったコンシューマキー
export HUBOT_CYBOZU_SECRET=123456789abcdef123456789abcdef123456789 # ソフトウェア登録時にもらったシークレットキー
export HUBOT_CYBOZU_CHATROOMID=1%23456ABCD	# チャットルームID。Hubotを常駐させたいチャットルームのURL後ろの「chatRoomID=」以下を貼り付ける。
  ```

6. Hubot を サイボウズLiveアダプターをくっつけて実行しましょう。
  ```sh
bin/hubot -a cybozulive
  ```

7. 以上で完了です。
## Caution
* Set API data accsess level "Z". otherwise, occur　an error. see https://developer.cybozulive.com/doc/current/pub/overview.html.
* Input a chatroomId in cybozulive. (e.g. "1%23456ABCD" of https://cybozulive.com/mpChat/view?chatRoomId=1%23456ABCD is chatRoomId)

## License
The MIT License. See `LICENSE` file.


