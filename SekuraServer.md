必要な機能や必要な知識をインプットします。

## sshのセットアップ方法
分からなければ、Qiitaの記事などを参照してください。  

#### クライアントPCのセットアップ方法について
1. 認証用の鍵を生成してください。  
`$ ssh-keygen  `  
`Generating public/private rsa key pair.`  
`Enter file in which to save the key (/home/Username/.ssh/id_rsa):` ← Enter or 作成したいフォルダーの指定をします。   
`reated directory '/home/Username/.ssh'. ` ← Enter    
`Enter passphrase (empty for no passphrase): ` ← Enter   
`Enter same passphrase again: ` ←  Enter  
`Your identification has been saved in /home/Username/.ssh/id_rsa.  `    
`Your public key has been saved in /home/Username/.ssh/id_rsa.pub.  `    
  
2. 公開鍵をコピーする。
`cat id_rsa.pub`
表示されるのでそれすべてをコピーしましょう。

#### SSHの設定 ～サーバー編～
1. 作成中


参考：[ssh-keygenの作成方法 -Linuxコマンド](https://webkaru.net/linux/ssh-keygen-command/)