# これは何？
[サイボウズLive](https://cybozulive.com/login)　というグループウェアのチャットで、[Hubot](https://hubot.github.com/)を使うためのアダプターです。

# 使い方

## 登録
1.まず Hubot 用のアカウントをサイボウズLiveを新規に作成してください。

2.[サイボウズLive デベロッパー登録](https://developer.cybozulive.com/apps/top)に行ってデベロッパー登録してください。

3.「アプリケーションを登録する」を押して、アプリケーション名等を設定してください。また次2つの項目は必ず説明通りに入力してください。

*アプリケーションの種類 : クライアント *   
*アクセスレベル : レベルZ *

4.

4. Install `hubot-cybozulive`.
  ```sh
npm install hubot-cybozulive --save
  ```

2. Set environment variables.
  ```sh
export HUBOT_CYBOZU_USERNAME=hoge@foober.com    # a cybozulive account username for hubot
export HUBOT_CYBOZU_PASSWORD=qwert123           # a cybozulive account password for hubot
export HUBOT_CYBOZU_KEY=abcdef123456789abcdef123456789abcdef123 # Consumer Key. see https://developer.cybozulive.com/apps/top
export HUBOT_CYBOZU_SECRET=123456789abcdef123456789abcdef123456789 # Consumer Secret. see https://developer.cybozulive.com/apps/top
export HUBOT_CYBOZU_CHATROOMID=1%23456ABCD	# chatRoomId. more detail, check Caution.
  ```

3. Run hubot with cybozulive adapter.
  ```sh
bin/hubot -a cybozulive
  ```

## Caution
* Set API data accsess level "Z". otherwise, occur　an error. see https://developer.cybozulive.com/doc/current/pub/overview.html.
* Input a chatroomId in cybozulive. (e.g. "1%23456ABCD" of https://cybozulive.com/mpChat/view?chatRoomId=1%23456ABCD is chatRoomId)

## License
The MIT License. See `LICENSE` file.


