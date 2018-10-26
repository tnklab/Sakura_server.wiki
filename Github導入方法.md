クライアント側でリモート操作を行うことを推奨する。

ターミナルを開いて、以下のものをインストール  
`sudo apt-get install git`  
`sudo apt-get install vim`  

.sshファイルを作成行ってない人がいれば作成を行う
`mkdir ~/.ssh`
`cd .ssh`

.sshファイルでGithubフォルダを作成する。  
'mkdir github'  
`cd github`  

'鍵の発行をする。'
ssh-keygen


`cat id_rsa`
コピーを行う。

githubのブラウザを開いて、SSHキーの認証登録をする。

configファイルの作成を行う。
`Host github.com`  
 `Hostname github.com`
 `User github.com`  
 `IdentityFile ~/.ssh/github/id_rsa`  






