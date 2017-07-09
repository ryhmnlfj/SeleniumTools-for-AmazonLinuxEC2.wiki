Welcome to the SeleniumTools-for-AmazonLinuxEC2 wiki!

# これは何?
Amazon Linux EC2 instance に Firefox と Chromium をインストールして、それに対応する Selenium の環境を整えるスクリプト群です。

今のところ、言語バインドをインストールするスクリプトは PHP (PHPUnit + facebook/webdriver) 向けだけですが、必要に応じて追加していきます。

# インストール手順
1. install-Firefox-AmazonLinux.sh
1. install-Chromium-AmazonLinux.sh
1. install-SeleniumServerStandalone+WebDrivers-AmazonLinux.sh
1. install-PHPUnit+facebook_webdriver-AmazonLinux.sh

の順番で実行してください。

Selenium Server Standalone などによりデフォルト位置が決められているものについては、mv hoge /usr/local/bin したり、シンボリックリンクを張るようにしています。 

置き場所の好みが分かれそうなものは、カレントディレクトリに展開するようになっています。適宜スクリプトを編集して、好きな場所にインストールしてください。