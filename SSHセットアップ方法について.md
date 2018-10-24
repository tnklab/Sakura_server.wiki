必要な機能や必要な知識をインプットします。


#### クライアントPCのセットアップ方法について
1. 認証用の鍵を生成してください。  
`$ ssh-keygen  `  
`Generating public/private rsa key pair.`  
`Enter file in which to save the key (/home/Username/.ssh/id_rsa):` ← Enter  
`reated directory '/home/Username/.ssh'. ` ← Enter    
`Enter passphrase (empty for no passphrase): ` ← Enter   
`Enter same passphrase again: ` ←  Enter  
`Your identification has been saved in /home/Username/.ssh/id_rsa.  `    
`Your public key has been saved in /home/Username/.ssh/id_rsa.pub.  `    
  
2. 公開鍵をコピーする。  
`cat id_rsa.pub`  
表示されるのでそれすべてをコピーしましょう。

3. configファイルの作成  
リモートサーバーの接続する際の設定ファイルを書き込みましょう。  
configファイルをテキストエディタで編集し、sshフォルダに保存しましょう。  
`Host 【接続名】`  
　`Hostname 『ホスト先のIPアドレス』`  
　`User 『ホスト先のUser名』`  
　`IdentityFile 『秘密鍵のPATH指定』`  
  
#### SSHの設定 ～サーバー編～
1. authorized_keysの作成を行い、クライアントでコピーした公開鍵を張り付ける。
`mkdir .ssh`  
`  `  
2. SSHサーバー設定を行う。
``

以上

参考：[ssh-keygenの作成方法 -Linuxコマンド](https://webkaru.net/linux/ssh-keygen-command/)  
参考：[sshサーバーの設定 -AdminWeb](https://webkaru.net/linux/ssh-keygen-command/)  