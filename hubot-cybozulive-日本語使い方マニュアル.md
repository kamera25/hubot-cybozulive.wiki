# これは何？
[サイボウズLive](https://cybozulive.com/login)　というグループウェアのチャットで、[Hubot](https://hubot.github.com/)を使うためのアダプターです。

# 使い方

## 登録
1. まず Hubot 用のアカウントをサイボウズLiveを新規に作成してください。  
![2015-01-17 13 47 06](https://cloud.githubusercontent.com/assets/3379453/5787783/604234e2-9e53-11e4-9fcf-5315001ae777.png)

2. [サイボウズLive デベロッパー登録](https://developer.cybozulive.com/apps/top)に行ってデベロッパー登録してください。   
![2015-01-17 14 16 50](https://cloud.githubusercontent.com/assets/3379453/5787784/96792ffc-9e53-11e4-817d-c086336b5316.jpg)

3. 「アプリケーションを登録する」を押して、アプリケーション名等を設定してください。また次2つの項目は必ず説明通りに入力してください。完了後、コンシューマキー(Consumer Key)とシークレットキー(Consumer Secret)が手に入ります。

 * アプリケーションの種類 : クライアント  
 * アクセスレベル : レベルZ   
![2015-01-12 14 23 19](https://cloud.githubusercontent.com/assets/3379453/5787781/43878b9a-9e53-11e4-9431-212cbcd6f3bf.jpg)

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
export HUBOT_CYBOZU_CHATROOMID=1%23456ABCD	# チャットルームID。以下に説明します。
  ```
 * チャットルームには何か1つ以上メッセージが書かれているようにしてください。(そうしないとエラーになります) 
 * チャットルームIDはHubotを常駐させたいチャットルームのURL後ろの「chatRoomID=」以下を貼り付けてください。   
     * (例 : チャットルームのURLが「[https://cybozulive.com/mpChat/view?chatRoomId=1%23456ABCD]()」の場合、 「1%23456ABCD」がチャットルームIDです。)  

6. Hubot を サイボウズLiveアダプターをくっつけて実行しましょう。
  ```sh
bin/hubot -a cybozulive
  ```

7. 以上で完了です。  
※動作例  
![動作例](https://cloud.githubusercontent.com/assets/3379453/10555917/de95c6a8-74b1-11e5-868d-a68219be824d.jpg)


## ライセンス
ライセンスは MIT ライセンスです。 `LICENSE` ファイルを確認してください.


