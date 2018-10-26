### はじめに  
 - クライアント側でリモート操作を行うことを推奨する。  
 - ある程度のコマンド操作を知っていること。  

### Github導入方法
1. ターミナルを開いて、以下のものをインストール  
`sudo apt-get install git`  
`sudo apt-get install vim`  

2. フォルダの作成  
※.sshファイルを作成行ってない人がいれば作成を行う  
`mkdir ~/.ssh`
`cd .ssh`  
※.sshファイルでGithubフォルダを作成する。  
`mkdir github`  
`cd github`  

3. 鍵の発行をする。
'鍵の発行をする。'
`ssh-keygen`

4. sshキーの認証登録
`cat id_rsa`
コピーを行う。

githubのブラウザを開いて、SSHキーの認証登録をする。

5. configファイルの作成を行う。  
`Host github.com`  
　`Hostname github.com`  
　`User github.com`  
　`IdentityFile ~/.ssh/github/id_rsa`  






