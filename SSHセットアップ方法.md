必要な機能や必要な知識をインプットします。
## クライアントPCでリモート操作する場合
### クライアントPCのセットアップ方法について
1. 認証用の鍵を生成してください。  
`$ ssh-keygen  `  
`Generating public/private rsa key pair.`  
`Enter file in which to save the key (/home/Username/.ssh/id_rsa):` ← Enter  
`reated directory '/home/Username/.ssh'. ` ← Enter    
`Enter passphrase (empty for no passphrase): ` ← Enter   
`Enter same passphrase again: ` ←  Enter  
`Your identification has been saved in /home/Username/.ssh/id_rsa.  `    
`Your public key has been saved in /home/Username/.ssh/id_rsa.pub.  `   
2. 公開鍵をサーバーに送る。  
`scp ~./.ssh/id_rsa.pub 『リモート名』@『サーバーアドレス』:~/.ssh/ `    
公開鍵をサーバーに送る。  
### サーバー側の設定を行う。  
1. 隠しフォルダの作成とsshのアクセス権変更  
`mkdir ~/.ssh/`  
`chmod 700 ~/.ssh/`  
sshフォルダーは所有者権限以外のセクションを0にする。  
2. 認証キーの作成と認証キーのアクセス権変更  
`cat id_rsa.pub >> authorized_keys`  
`chmod 600 authorized_keys`   
`rm id_rsa.pub`　  
実行する鍵ではないので、600番のアクセス権に設定を行う。  

3. SSHDファイルの設定を行う。  
`cd /etc/ssh/`  
`sudo vim sshd_config`  
修正箇所↓  
`#RSAAuthentication yes`  
`#PubkeyAuthentication yes`  
`#AuthorizedKeysFile     .ssh/authorized_keys`  
※vimはテキストエディタです。使えない人は他のエディタを使ってください。  
4. configファイルの作成   
リモートサーバーの接続する際の設定ファイルを書き込みましょう。  
configファイルをテキストエディタで編集し、sshフォルダに保存しましょう。  
`Host 【接続名】`  
`Hostname 『ホスト先のIPアドレス』`  
`User 『ホスト先のUser名』`  
`IdentityFile 『秘密鍵のPATH指定』`  
  
### SSHの設定 （応用編）  
#### パスワード入力をなしにする。  
1. authorized.keyを作成する。   

2. シェルファイルでSSHアクセスの自動化を行う。  

以上  

参考：[ssh-keygenの作成方法 -Linuxコマンド](https://webkaru.net/linux/ssh-keygen-command/)  
参考：[sshサーバーの設定 -AdminWeb](https://webkaru.net/linux/ssh-keygen-command/)  