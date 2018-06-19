Require: Windows 7 Windows SP1 upgrade & .NET Framework 4.6. Visual Studio 

必要な条件: Windows７SP1にアップグレード & .NET Framework 4.6. Visual Studio

必要條件: Windows系統需要升級至SP1版本並安裝.NET Framework 4.6 Visual Studio

1)Install Git, Gitをインストール, 安裝git管理程序

[http://git-scm.com/download/win](http://git-scm.com/download/win)

2）Install NodeJS > v10, NodeJS > v10をインストール, 安裝NodeJS v10以上版本

[https://nodejs.org/en/](https://nodejs.org/en/)

3）使用超級用戶權限打開DOS窗口

4）安裝windows Python 工具
```
npm i -g windows-build-tools
```
5) 安裝windows 編譯工具
```
npm i -g node-gyp
```

選擇安裝路徑，建立安裝目錄（任意）

3）cd到建立的安裝目錄，通過npm命令安裝CoNET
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
