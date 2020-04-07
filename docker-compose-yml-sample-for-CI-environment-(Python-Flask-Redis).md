 [https://www.digitalocean.com/community/tutorials/how-to-configure-a-continuous-integration-testing-environment-with-docker-and-docker-compose-on-ubuntu-16-04](Orignial)



如何在Ubuntu 16.04上使用Docker和Docker Compose配置持續集成測試環境
2016年11月3日更新 32.6k 意見UBUNTUDOCKER配置管理UBUNTU 16.04 
68930a325bec611115077ff82a88ba57ce370372
由梅麗莎·安德森

成為作者

介紹
持續集成（CI）是指開發人員盡可能頻繁地集成代碼，並且在每次提交被自動構建合併到共享存儲庫之前和之後都經過測試的實踐。

CI可以加快您的開發過程，並最大程度地降低生產中關鍵問題的風險，但是設置起來並不容易。自動化構建在不同的環境中運行，在該環境中，運行時依賴項的安裝和外部服務的配置可能與本地環境和開發環境不同。

Docker是一個容器化平台，旨在簡化環境標準化問題，因此也可以對應用程序的部署進行標準化（有關Docker的更多信息）。對於開發人員，Docker允許您通過在本地容器中運行應用程序組件來在本地計算機上模擬生產環境。這些容器可以使用Docker Compose輕鬆實現自動化，而與應用程序和底層操作系統無關。

本教程使用Docker Compose演示CI工作流的自動化。

我們將創建一個Dockerized“ Hello world”類型的Python應用程序和一個Bash測試腳本。Python應用程序將需要運行兩個容器：一個用於應用程序本身，一個Redis容器用於存儲作為應用程序依賴項所需的存儲。

然後，測試腳本將在其自己的容器中進行Docker化，並將整個測試環境移至docker-compose.test.yml文件，以便我們確保在全新統一的應用程序環境中運行每個測試執行。

這種方法顯示了每次測試時如何為應用程序構建相同的全新測試環境，包括其依賴項。

因此，我們獨立於被測應用程序和基礎架構自動執行CI工作流。

先決條件
在開始之前，您將需要：

具有具有sudo特權的非root用戶的Ubuntu 16.04服務器。Ubuntu 16.04的初始服務器設置介紹瞭如何進行設置。
Docker，按照如何在Ubuntu 16.04上安裝和使用Docker的步驟1和2進行安裝。
Docker Compose，按照如何在Ubuntu 16.04上安裝Docker Compose中的步驟1 安裝
第1步-創建“ Hello World” Python應用程序
在這一步中，我們將創建一個簡單的Python應用程序，作為可以使用此設置測試的應用程序類型的示例。

通過執行以下操作為我們的應用程序創建一個新目錄：

cd ~
mkdir hello_world
cd hello_world
app.py使用nano編輯一個新文件：

nano app.py
添加以下內容：

app.py
from flask import Flask
from redis import Redis




app = Flask(__name__)
redis = Redis(host="redis")




@app.route("/")
def hello():
    visits = redis.incr('counter')
    html = "<h3>Hello World!</h3>" \
           "<b>Visits:</b> {visits}" \
           "<br/>"
    return html.format(visits=visits)




if __name__ == "__main__":
    app.run(host="0.0.0.0", port=80)
完成後，保存並退出文件。

app.py是基於Flask的Web應用程序，可連接到Redis數據服務。該行visits = redis.incr('counter')增加了訪問次數，並將此值保留在Redis中。最後，Hello World帶有訪問次數的消息將以HTML格式返回。

我們的應用有兩個依賴，Flask並且Redis，你可以在頭兩行看到的。必須先定義這些依賴關係，然後才能執行應用程序。

打開一個新文件：

nano requirements.txt
添加內容：

requirements.txt
Flask
Redis
完成後，保存並退出文件。既然我們已經定義了需求，我們將在稍後將其放置到位docker-compose.yml，我們就可以進行下一步了。

第2步-Dockerize“ Hello World”應用程序
Docker使用一個名為的文件Dockerfile來指示為給定應用程序構建Docker映像所需的步驟。編輯一個新文件：

nano Dockerfile
添加以下內容：

Docker文件
FROM python:2.7


WORKDIR /app


ADD requirements.txt /app/requirements.txt
RUN pip install -r requirements.txt


ADD app.py /app/app.py


EXPOSE 80


CMD ["python", "app.py"]
讓我們分析每一行的含義：

FROM python:2.7：表示我們的“ Hello World”應用程序映像是根據官方python:2.7Docker映像構建的
WORKDIR /app：將Docker映像內的工作目錄設置為 /app
ADD requirements.txt /app/requirements.txt：將文件添加requirements.txt到我們的Docker映像中
RUN pip install -r requirements.txt：安裝應用程序的pip依賴項
ADD app.py /app/app.py：將我們的應用程序源代碼添加到Docker映像中
EXPOSE 80：表示可以在端口80（標準公共Web端口）訪問我們的應用程序
CMD ["python", "app.py"]：啟動我們的應用程序的命令
保存並退出文件。該Dockerfile文件包含構建“ Hello World”應用程序的主要組件所需的所有信息。

依賴
現在我們來看例子的更複雜的部分。我們的應用程序需要Redis作為外部服務。在傳統的Linux環境中，這種依賴類型很難每次都以相同的方式設置，但是使用Docker Compose，我們可以每次以可重複的方式對其進行設置。

讓我們創建一個docker-compose.yml文件以開始使用Docker Compose。

編輯一個新文件：

nano docker-compose.yml
添加以下內容：

docker-compose.yml
web:
  build: .
  dockerfile: Dockerfile
  links:
    - redis
  ports:
    - "80:80"
redis:
  image: redis
該Docker Compose文件指示如何在兩個Docker容器中本地啟動“ Hello World”應用程序。

它定義了兩個容器，web和redis。

web使用當前目錄作為build上下文，並根據Dockerfile剛剛創建的文件構建Python應用程序。這是我們僅為Python應用程序製作的本地Docker映像。它定義了到redis容器的鏈接，以便可以訪問redis容器IP。它還可以使用Ubuntu服務器的公共IP從Internet公開訪問端口80
redis從名為的標準公共Docker映像執行redis。
完成後，保存並退出文件。

步驟3 —部署“ Hello World”應用程序
在這一步中，我們將部署該應用程序，最後將可以通過Internet對其進行訪問。就您的部署工作流而言，您可以將其視為開發，階段或生產環境，因為您可以以相同的方式多次部署應用程序。

在docker-compose.yml和Dockerfile文件允許您通過執行自動本地環境的部署：

docker-compose -f ~/hello_world/docker-compose.yml build
docker-compose -f ~/hello_world/docker-compose.yml up -d
第一行從Dockerfile文件構建本地應用程序映像。第二行按照文件中指定的方式在守護程序模式（）中運行web和redis容器。-ddocker-compose.yml

通過執行以下命令檢查是否已創建應用程序容器：

docker ps
這應該顯示兩個正在運行的容器，分別名為helloworld_web_1和helloworld_redis_1。

讓我們檢查一下應用程序是否啟動。我們可以helloworld_web_1通過執行以下命令獲取容器的IP ：

WEB_APP_IP=$(docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' helloworld_web_1)
echo $WEB_APP_IP
檢查Web應用程序是否返回正確的消息：

curl http://${WEB_APP_IP}:80
這應該返回類似：

輸出量
<h3>Hello World!</h3><b>Visits:</b> 2<br/>
每次您訪問此端點時，訪問次數都會增加。您還可以通過訪問Ubuntu服務器的公共IP地址，從瀏覽器訪問“ Hello World”應用程序。

如何自定義自己的應用程序
設置您自己的應用程序的關鍵是將您的應用程序放在其自己的Docker容器中，並從其自己的容器中運行每個依賴項。然後，您可以使用Docker Compose定義容器之間的關係，如示例所示。這篇Docker Compose文章更加詳細地介紹了Docker Compose。

有關如何使應用程序跨多個容器運行的另一個示例，請閱讀本文，了解如何通過Docker Compose運行WordPress和phpMyAdmin。

第4步-創建測試腳本
現在，我們將為我們的Python應用程序創建一個測試腳本。這將是一個簡單的腳本，用於檢查應用程序的HTTP輸出。該腳本是您可能希望在持續集成部署過程中運行的測試類型的示例。

編輯一個新文件：

nano test.sh
添加以下內容：

test.sh
sleep 5
if curl web | grep -q '<b>Visits:</b> '; then
  echo "Tests passed!"
  exit 0
else
  echo "Tests failed!"
  exit 1
fi
test.sh測試“ Hello World”應用程序的基本Web連接性。它使用cURL檢索訪問次數並報告是否通過了測試。

第5步-創建測試環境
為了測試我們的應用程序，我們需要部署一個測試環境。並且，我們要確保它與在步驟3中創建的實時應用程序環境相同。

首先，我們需要通過創建一個新的Dockerfile文件來對我們的測試腳本進行Docker化。編輯一個新文件：

nano Dockerfile.test
添加以下內容：

Dockerfile.test
FROM ubuntu:xenial


RUN apt-get update && apt-get install -yq curl && apt-get clean


WORKDIR /app


ADD test.sh /app/test.sh


CMD ["bash", "test.sh"]
Dockerfile.test擴展正式ubuntu:xenial映像以安裝curl 依賴項，添加tests.sh到映像文件系統，並指示CMD使用Bash執行測試腳本的命令。

將我們的測試進行Docker化後，就可以以可複制且不可知的方式執行它們。

下一步是將測試容器鏈接到“ Hello World”應用程序。這是Docker Compose再次提供幫助的地方。編輯一個新文件：

nano docker-compose.test.yml
添加以下內容：

docker-compose.test.yml
sut:
  build: .
  dockerfile: Dockerfile.test
  links:
    - web
web:
  build: .
  dockerfile: Dockerfile
  links:
    - redis
redis:
  image: redis
Docker Compose文件的後半部分以與上一個文件相同的方式部署主web應用程序及其redis依賴項docker-compose.yml。這是指定web和redis容器的文件部分。唯一的區別是該web容器不再暴露端口80，因此在測試過程中該應用程序將無法通過公共Internet使用。因此，您可以看到我們在構建應用程序及其依賴項與在實時部署中完全相同。

該docker-compose.test.yml文件還定義了一個負責執行集成測試的sut容器（為被測系統命名 ）。該sut容器指定當前目錄為我們的build目錄，並指定了Dockerfile.test文件。它鏈接到web容器，因此我們的test.sh腳本可以訪問應用程序容器的IP地址。

如何自定義自己的應用程序

請注意，其中docker-compose.test.yml可能包括數十個外部服務和多個測試容器。Docker將能夠在單個主機上運行所有這些依賴項，因為每個容器都共享底層操作系統。

如果您要在應用程序上運行更多測試，則可以為它們創建其他Dockerfile，類似於Dockerfile.test上面顯示的文件。

然後，您可以sut在docker-compose.test.yml文件的容器下方添加其他容器，並引用其他Dockerfile。

第6步-測試“ Hello World”應用程序
最後，將Docker的構想從本地環境擴展到測試環境，我們通過執行以下操作來使用Docker自動測試我們的應用程序：

docker-compose -f ~/hello_world/docker-compose.test.yml -p ci build
此命令生成所需的本地圖像docker-compose.test.yml。注意，我們-f用來指向docker-compose.test.yml和-p指示一個特定的項目名稱。

現在，通過執行以下操作來啟動新的測試環境：

docker-compose -f ~/hello_world/docker-compose.test.yml -p ci up -d
Output
Creating ci_redis_1
Creating ci_web_1
Creating ci_sut_1
sut通過執行以下命令檢查容器的輸出：

docker logs -f ci_sut_1
輸出量
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100    42  100    42    0     0   3902      0 --:--:-- --:--:-- --:--:--  4200
Tests passed!
最後，檢查sut容器的退出代碼以驗證測試是否通過：

docker wait ci_sut_1
輸出量
0
這個命令執行後，該值$?將是0，如果測試通過。否則，我們的應用程序測試將失敗。

請注意，其他CI工具可以克隆我們的代碼存儲庫並執行這幾條命令，以驗證測試是否通過了應用程序的最新版本，而不必擔心運行時依賴性或外部服務配置。

而已！我們已經在與生產環境相同的全新構建環境中成功運行了測試。

結論
多虧了Docker和Docker Compose，我們能夠自動化構建應用程序（Dockerfile），部署本地環境（docker-compose.yml），構建測試映像（Dockerfile.test）並docker-compose.test.yml為任何應用程序執行（集成）測試（）。

特別是，使用docker-compose.test.yml文件進行測試的優勢在於測試過程是：

可自動化：工具的執行docker-compose.test.yml方式獨立於被測應用程序
輕量級：可以在單個主機上部署數百個外部服務，以模擬複雜的（集成）測試環境
不可知論：避免CI提供程序鎖定，並且您的測試可以在支持Docker的任何基礎架構和任何操作系統上運行
不可變：通過本地計算機的測試將通過CI工具
本教程顯示瞭如何測試簡單的“ Hello World”應用程序的示例。

現在是時候使用您自己的應用程序文件了，對您自己的應用程序測試腳本進行Docker化，並創建自己docker-compose.test.yml的應用程序以在一個全新且不可變的環境中測試您的應用程序。