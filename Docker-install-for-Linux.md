安裝Docker Compose
預計閱讀時間： 7分鐘
您可以在macOS，Windows和64位Linux上運行Compose。

前提條件
Docker Compose依靠Docker Engine進行有意義的工作，因此請確保根據您的設置在本地或遠程安裝Docker Engine。

在Mac和Windows的Docker桌面等桌面系統上，這些桌面安裝中包含Docker Compose。

在Linux系統上，首先 按照“獲取Docker”頁面上的說明為您的操作系統安裝 Docker，然後返回此處以獲取有關在Linux系統上安裝Compose的說明。

要以非root用戶身份運行Compose，請參閱以非root用戶身份管理Docker。

安裝撰寫
請按照以下說明在Mac，Windows，Windows Server 2016或Linux系統上安裝Compose，或查找其他替代方法，例如使用pip Python軟件包管理器或將Compose作為容器安裝。

安裝其他版本

以下說明概述了Compose 當前穩定版本（v1.25.4）的安裝。要安裝其他版本的Compose，請用所需的版本號替換給定的發行號。還列出了Compose版本，可以在GitHub上的Compose存儲庫版本頁面上直接下載 。要安裝Compose 的預發行版本，請參閱“ 安裝預發行的內部版本” 部分。

在Linux系統上安裝
在Linux上，您可以從GitHub上的Compose存儲庫發行頁面下載Docker Compose二進製文件。按照鏈接中的說明進行操作，其中包括curl在終端中運行命令以下載二進製文件。這些分步說明也包含在下面。

對於alpine，需要以下依賴包： 
<pre>
py-pip，python-dev，libffi-dev，openssl-dev，gcc，libc-dev，make。
</pre>
運行以下命令以下載Docker Compose的當前穩定版本：
<pre>
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
</pre>
要安裝其他版本的Compose，請替換1.25.4 為要使用的Compose版本。
如果使用進行安裝時遇到問題curl，請參見 上方的“ 備用安裝選項”標籤。

將可執行權限應用於二進製文件：
<pre>
sudo chmod +x /usr/local/bin/docker-compose
</pre>
注意：如果命令docker-compose在安裝後失敗，請檢查路徑。您也可以創建指向/usr/bin或路徑中任何其他目錄的符號鏈接。
例如：
<pre>
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
</pre>安裝Docker Compose
預計閱讀時間： 7分鐘


docker container rm -f -v myapp_web_1 myapp_db_1 ...
卸載
如果使用curl以下命令卸載Docker Compose ：

sudo rm /usr/local/bin/docker-compose
如果使用pip以下命令卸載Docker Compose ：

pip uninstall docker-compose
出現“權限被拒絕”錯誤？

如果使用以上兩種方法中的任何一種都會出現“權限被拒絕”錯誤，則可能是您沒有適當的權限刪除 docker-compose。要強制刪除，請先sudo執行以上任一命令，然後再次運行。
下一步去哪裡
用戶指南
入門
開始使用Django
開始使用Rails
開始使用WordPress
命令行參考
撰寫文件參考
撰寫，編排，安裝，安裝，碼頭工人，文檔
