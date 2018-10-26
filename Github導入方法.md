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
鍵の発行を行い、鍵の保存をGithubフォルダに指定する。  
（※注意　しっかりと英語文を読み取ろう。）  
`$ ssh-keygen `  
`Generating public/private rsa key pair.`  
`Enter file in which to save the key (/home/Username/.ssh/id_rsa): ← githubフォルダに保存`  
`reated directory '/home/Username/.ssh'. ← Enter`  
`Enter passphrase (empty for no passphrase): ← Enter`  
`Enter same passphrase again: ← Enter`  
`Your identification has been saved in /home/Username/.ssh/id_rsa. `  
`Your public key has been saved in /home/Username/.ssh/id_rsa.pub.`  
4. sshキーの認証登録  
`cat id_rsa_pub`
共通鍵のコピーを行い、Githubにて登録を行う。  
githubのブラウザを開いて、SSHキーの認証登録をする。  

5. configファイルの作成を行う。   
`vim config`  
Configファイルの作成を行い、以下のコードを入力する。↓  
`Host github.com`  
　`Hostname github.com`  
　`User github.com`  
　`IdentityFile ~/.ssh/github/id_rsa`  






