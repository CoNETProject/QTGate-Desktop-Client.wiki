**Require**: Windows 7 Windows SP1 upgrade & .NET Framework 4.6.

**必要な条件**: Windows７SP1にアップグレード & .NET Framework 4.6.

**必要條件**: Windows系統需要升級至SP1版本並安裝.NET Framework 4.6

**1）Check and finish all windows 7 update, Windows７アップデータを全て完了すること, 請完成所有Windows7的系統升級**

![update](https://www.conettech.ca/images/windowsUpdate.png)

**2）Install Visual Studio Community, Visual Studio Communityをインストール, 安裝Visual Studio Community**

[https://www.visualstudio.com/free-developer-offers/](https://www.visualstudio.com/free-developer-offers/)

![update](https://www.conettech.ca/images/VS.png)

**3）Install Git, Gitをインストール, 安裝git管理程序**

[http://git-scm.com/download/win](http://git-scm.com/download/win)

![update](https://www.conettech.ca/images/gitInstall.png)

**4）Install NodeJS > v10, NodeJS > v10をインストール, 安裝NodeJS v10以上版本**

[https://nodejs.org/en/](https://nodejs.org/en/)

![update](https://www.conettech.ca/images/nodeJS.png)

**5）Open CMD windows with administrator, administratorでコマンドを開く, 以管理員身份打開DOS窗口**

![update](https://www.conettech.ca/images/adCmd.png)

**6）Install Windows Python tool, Pythonツールをインストール, 安裝Python工具**
```
npm i -g windows-build-tools node-gyp
```

**7）Make conet direct **
```
npm i conet
```

4）初始化
```
npm i
```

5）運行CoNET
```
node node_module\conet\core\main false true
```

6)通過瀏覽器打開本地CoNET管理頁面: http://localhost:3000/
