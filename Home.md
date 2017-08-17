Welcome to the SeleniumTools-for-AmazonLinuxEC2 wiki!

# これは何?
Amazon Linux EC2 instance に Firefox と Chromium をインストールして、それに対応する Selenium の環境を整えるスクリプト群です。

今のところ、言語バインドをインストールするスクリプトは PHP (PHPUnit + phpunit/phpunit-selenium, PHPUnit + facebook/webdriver) 向けだけですが、必要に応じて追加していきます。

# インストール手順
1. install-Firefox-AmazonLinux.sh
1. install-Chromium-AmazonLinux.sh
1. install-SeleniumServerStandalone+WebDrivers-AmazonLinux.sh
1. install-PHPUnit+facebook_webdriver-AmazonLinux.sh

の順番で実行してください。

Selenium Standalone Server などによりデフォルト位置が決められているものについては、mv hoge /usr/local/bin したり、シンボリックリンクを張るようにしています。 

置き場所の好みが分かれそうなものは、カレントディレクトリに展開するようになっています。適宜スクリプトを編集して、お好きな場所にインストールしてください。

# テスト実行手順
run-Xvfb+SeleniumServerStandalone-AmazonLinux.sh を参考に、Xvfb -> SeleniumStandaloneServer の順番で起動した後、テストスクリプトを実行してください。

# インストール手順(2台構成の場合)
## Selenium Server側
Server側には、Selenium Standalone Server、ブラウザとそれに対応する WebDriver をインストールします。

1. install-Firefox-AmazonLinux.sh
1. install-Chromium-AmazonLinux.sh
1. install-SeleniumServerStandalone+WebDrivers-AmazonLinux.sh

の順番で実行してください。

## Selenium Client側
Client側には、言語バインド(Client)だけインストールします。下記のスクリプトだけ実行してください。

1. install-PHPUnit+facebook_webdriver-AmazonLinux.sh

テストスクリプトで Server側のIPアドレスと Selenium Standalone Server のポート(デフォルトで4444番)を指定することで、Server側のブラウザを介して対象Webサイトのテストを実行できます。
