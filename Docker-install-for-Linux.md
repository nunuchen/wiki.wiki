獲取Docker Engine-Ubuntu社區
預計閱讀時間： 12分鐘
要開始在Ubuntu上使用Docker Engine-社區，請確保您 滿足前提條件，然後 安裝Docker。

前提條件
Docker EE客戶
要安裝Docker企業版（Docker EE），請轉到 獲取適用於Ubuntu的Docker EE， 而不是本主題。

要了解有關Docker EE的更多信息，請參閱 Docker Enterprise Edition。

操作系統要求
要安裝Docker Engine-Community，您需要以下Ubuntu版本之一的64位版本：

義安19.10
仿生18.04（LTS）
Xenial 16.04（LTS）
泊塢窗引擎-社區支持上x86_64（或amd64）armhf，arm64，s390x （IBM Z），和ppc64le（IBM的Power）架構。

卸載舊版本
泊塢窗的舊版本被稱為docker，docker.io或docker-engine。如果已安裝，請卸載它們：

$ sudo apt-get remove docker docker-engine docker.io containerd runc
如果apt-get報告未安裝這些軟件包，則可以。

的內容（/var/lib/docker/包括圖像，容器，捲和網絡）被保留。現在稱為Docker Engine-Community軟件包docker-ce。

支持的存儲驅動程序
泊塢窗引擎-在Ubuntu社區的支持overlay2，aufs和btrfs存儲驅動程序。

注意：在Docker Engine-Enterprise中，btrfs僅在SLES上受支持。有關更多詳細信息，請參見btrfs上的文檔 。

對於Linux內核版本4和更高版本上的新安裝，overlay2 受支持，並且優於aufs。Docker Engine-社區overlay2 默認使用存儲驅動程序。如果需要使用aufs，則需要手動配置。見aufs

安裝Docker引擎-社區
您可以根據需要以不同的方式安裝Docker Engine-Community：

大多數用戶會 設置Docker的存儲庫並從中進行安裝，以簡化安裝和升級任務。這是推薦的方法。

一些用戶下載並手動安裝 DEB軟件包， 並完全手動管理升級。這在諸如在無法訪問互聯網的空白系統上安裝Docker的情況下很有用。

在測試和開發環境中，一些用戶選擇使用自動 便利腳本來安裝Docker。

使用存儲庫安裝
在新主機上首次安裝Docker Engine-Community之前，需要設置Docker存儲庫。之後，您可以從存儲庫安裝和更新Docker。

設置存儲庫
更新apt包索引：
<pre>
$ sudo apt-get update
</pre>
安裝軟件包以允許apt通過HTTPS使用存儲庫：
<pre>
$ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
</pre>
添加Docker的官方GPG密鑰：
<pre>
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
</pre>
9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88通過搜索指紋的後8個字符，驗證您現在是否擁有帶有指紋的密鑰 。

<pre>
$ sudo apt-key fingerprint 0EBFCD88
</pre>
    
pub   rsa4096 2017-02-22 [SCEA]
      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
sub   rsa4096 2017-02-22 [S]
使用以下命令來設置穩定的存儲庫。要添加 每晚或測試存儲庫，請在以下命令中的單詞後面添加nightly或test（或兩者）stable。了解每晚和測試頻道。

注意：下面的lsb_release -cs子命令返回Ubuntu發行版的名稱，例如xenial。有時，在Linux Mint等發行版中，您可能需要更改$(lsb_release -cs) 為父Ubuntu發行版。例如，如果您使用 Linux Mint Tessa，則可以使用bionic。Docker不對未經測試和不受支持的Ubuntu發行版提供任何保證。

x86_64 / amd64
臂架
臂64
ppc64le（IBM Power）
s390x（IBM Z）
<pre>
$ sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
</pre>
安裝DOCKER ENGINE-社區
更新apt包索引。

<pre>
$ sudo apt-get update
</pre>
安裝最新版本的Docker Engine-Community和containerd，或者轉到下一步安裝特定版本：

<pre>
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
</pre>
有多個Docker存儲庫嗎？

如果您啟用了多個Docker存儲庫，則在未在apt-get installor apt-get update命令中指定版本的情況下進行安裝或更新將始終安裝可能的最高版本，這可能不適合您的穩定性需求。

要安裝特定版本的Docker Engine-Community，請在存儲庫中列出可用版本，然後選擇並安裝：

一個。列出您的倉庫中可用的版本：

<pre>
$ apt-cache madison docker-ce
</pre>
<pre>
  docker-ce | 5:18.09.1~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 5:18.09.0~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 18.06.1~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 18.06.0~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  ...
</pre>

b。使用第二列中的版本字符串安裝特定版本，例如5:18.09.1~3-0~ubuntu-xenial。
<pre>
$ sudo apt-get install docker-ce=5:19.03.8~3-0~ubuntu-bionic docker-ce-cli=5:19.03.8~3-0~ubuntu-bionic containerd.io
</pre>
通過運行hello-world 映像來驗證是否正確安裝了Docker Engine-Community 。
<pre>
$ sudo docker run hello-world
</pre>
此命令下載測試圖像並在容器中運行它。容器運行時，它會打印參考消息並退出。

Docker Engine-Community已安裝並正在運行。該docker組已創建，但未添加任何用戶。您需要使用sudo來運行Docker命令。繼續進行Linux後安裝，以允許非特權用戶運行Docker命令以及其他可選配置步驟。

升級DOCKER ENGINE-社區
要升級Docker Engine-Community，請先運行sudo apt-get update，然後按照 安裝說明進行操作，選擇要安裝的新版本。

從軟件包安裝
如果您不能使用Docker的存儲庫來安裝Docker Engine-Community，則可以下載該.deb版本的 文件並手動安裝。每次升級Docker時，都需要下載一個新文件。

去https://download.docker.com/linux/ubuntu/dists/選擇你的Ubuntu版本，瀏覽pool/stable/，選擇amd64， armhf，arm64，ppc64el，或s390x，並下載.deb文件對於泊塢窗引擎-要安裝社區版本。

注意：要安裝夜間 軟件包，stable請將URL中的單詞更改 為nightly。 了解每晚和測試頻道。

安裝Docker Engine-Community，將下面的路徑更改為您下載Docker軟件包的路徑。

$ sudo dpkg -i /path/to/package.deb
Docker守護程序會自動啟動。

通過運行hello-world 映像來驗證是否正確安裝了Docker Engine-Community 。

$ sudo docker run hello-world
此命令下載測試圖像並在容器中運行它。容器運行時，它會打印參考消息並退出。

Docker Engine-Community已安裝並正在運行。該docker組已創建，但未添加任何用戶。您需要使用sudo來運行Docker命令。繼續執行Linux的安裝後步驟， 以允許非特權用戶運行Docker命令以及其他可選配置步驟。

升級DOCKER ENGINE-社區
要升級Docker Engine-Community，請下載較新的軟件包文件，然後重複 安裝過程，指向新文件。

使用便捷腳本安裝
Docker在get.docker.com 和test.docker.com上提供了便利腳本，用於將Docker Engine-Community的邊緣版本和測試版本快速且非交互地安裝到開發環境中。腳本的源代碼在 docker-install存儲庫中。 不建議在生產環境中使用這些腳本，在使用它們之前，您應該了解潛在的風險：

腳本需要運行root或具有sudo特權。因此，在運行腳本之前，應仔細檢查和審核腳本。
這些腳本嘗試檢測Linux發行版和版本，並為您配置軟件包管理系統。此外，腳本不允許您自定義任何安裝參數。從Docker的角度或您自己組織的準則和標準的角度來看，這可能導致不支持的配置。
這些腳本將安裝軟件包管理器的所有依賴項和建議，而無需進行確認。根據主機的當前配置，這可能會安裝大量軟件包。
該腳本未提供用於指定要安裝哪個版本的Docker的選項，而是安裝了在“ edge”通道中發布的最新版本。
如果已使用其他機制將Docker安裝在主機上，請不要使用便捷腳本。
本示例使用get.docker.com上的腳本在Linux上安裝最新版本的Docker Engine-Community。要安裝最新的測試版本，請改用test.docker.com。在下面的每個命令，取代每次出現get用test。

警告：

在本地運行它們之前，請務必檢查從Internet下載的腳本。

$ curl -fsSL https://get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh

<output truncated>
如果您想以非root用戶身份使用Docker，則現在應考慮使用類似以下方式將用戶添加到“ docker”組：

  sudo usermod -aG docker your-user
請記住註銷並重新登錄才能生效！

警告：

將用戶添加到“泊塢窗”組後，他們可以運行容器，該容器可用於在Docker主機上獲得root特權。 有關更多信息，請參考 Docker Daemon Attack Surface。

Docker Engine-社區已安裝。它會自動在DEB基於發行版的系統上啟動。在 RPM基於發行版的系統上，您需要使用相應的systemctl或service命令手動啟動它 。如消息所示，默認情況下，非root用戶不能運行Docker命令。

注意事項：

要安裝沒有root特權的Docker，請參閱 以非root用戶身份運行Docker守護程序（無根模式）。

無根模式目前可作為實驗功能。

使用便捷腳本後升級DOCKER
如果使用便捷腳本安裝了Docker，則應直接使用包管理器升級Docker。重新運行便利程序腳本沒有任何好處，如果嘗試重新添加已經添加到主機的存儲庫，則可能導致問題。

卸載Docker 社區
卸載Docker Engine-Community軟件包：

$ sudo apt-get purge docker-ce
主機上的映像，容器，卷或自定義配置文件不會自動刪除。要刪除所有圖像，容器和卷：

$ sudo rm -rf /var/lib/docker

您必須手動刪除所有已編輯的配置文件。