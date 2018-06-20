**Require**: Windows XP Windows SP1 upgrade

**必要な条件**: Window XP SP1にアップグレード

**必要條件**: Windows XP系統需要升級至SP1版本並安裝

**1）Check and finish all windows XP update, Windows XPアップデータを全て完了すること, 請完成所有WindowsXP的系統升級**

![update](https://www.conettech.ca/images/windowsUpdate.png)

**2）Install NodeJS > v10, NodeJS > v10をインストール, 安裝NodeJS v10以上版本**

[https://nodejs.org/en/](https://nodejs.org/en/)

![update](https://www.conettech.ca/images/nodeJS.png)

**3）Open CMD windows with administrator, administratorでコマンドを開く, 以管理員身份打開DOS窗口**

![update](https://www.conettech.ca/images/adCmd.png)

**4）Install Windows Python tool, Pythonツールをインストール, 安裝Python工具**
```
npm i -g windows-build-tools node-gyp
```

**5）Install CoNET platform for windows, CoNET windows端末をインストール, 安裝CoNET windows 平台**

[https://github.com/QTGate/QTGate-Desktop-Client](https://github.com/QTGate/QTGate-Desktop-Client)

## Install CoNET platform from NPM
## NPMによるCoNET端末をインストール
## 通過NPM來安裝CoNET平台

Do step 1 to 4, ステップ１から４までをしてください, 請做上述步驟1至4

**5）Install CoNET, CoNET端末をインストール, 安裝CoNET平台**
```
C:\> mkdir conet
C:\> cd conet
C:\conet> npm i conet
C:\conet> node node_module\conet\core\main true false
```

**6）Open local web with browser for start CoNET, ブラザーでローカルサーバーを開く, 通過瀏覽器打開CoNET的管理頁面**
```
http://localhost:3000
```

