使用基本 Docker 指令建立 PHP + Apache 環境

# 建立並執行 container
接著使用 docker run 指令來建立並執行 container，下面是參數說明：

--name my-php-apache：設定 container 名稱為 my-php-apache
-d：container 在背景執行
-p 8000:80：指定一個 port，host 對外開 8000 port，container 對內開 80 port
php:7.1-apache：使用 PHP 官方在 Docker Hub 上提供的 7.1-apache tag 的 image
<pre>
$ docker run --name my-php-apache -d -p 8000:80 php:7.1-apache
08e5975c8a279087db637782181f458cad2a10d5086454b418301de387c1ceb8
</pre>

# 確定 container 是否成功執行
使用 docker ps 指令來確定 container 是否成功執行 (查看正在執行的 container 狀態)

<pre>
$ docker ps
CONTAINER ID   IMAGE            COMMAND                  CREATED          STATUS          PORTS                  NAMES
08e5975c8a27   php:7.1-apache   "docker-php-entryp..."   11 seconds ago   Up 10 seconds   0.0.0.0:8000->80/tcp   my-php-apache
</pre>

查詢主機的 IP 位址
接著是查詢主機的 IP 位址，如果是 Linux 或 masOS 可使用 ifconfig 指令，如果是 Windows 則是使用 ipconfig 指令

<pre>
$ ifconfig
...
ens33   Link encap:Ethernet  HWaddr 00:0c:29:89:a0:57
        inet addr:192.168.191.130  Bcast:192.168.191.255  Mask:255.255.255.0
        inet6 addr: fe38::ec00:21cf:ce7f:1e8d/64 Scope:Link
        UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
        RX packets:131354 errors:0 dropped:0 overruns:0 frame:0
        TX packets:19549 errors:0 dropped:0 overruns:0 carrier:0
        collisions:0 txqueuelen:1000
        RX bytes:190319852 (190.3 MB)  TX bytes:1769853 (1.7 MB)
...
</pre>

查看服務頁面顯示 403 錯誤
開啟瀏覽器並輸入網址 [ip-address]:8000 (Port 是剛剛建立 container 時設定的)，會發現出現 403 錯誤，原因是因為我們還沒在 Apache web server 的根目錄 /var/www/html 下放首頁 index.php 或 index.html：



![](https://i.imgur.com/SsdyPXI.png)

# 進入 container 新增 index.html
所以接著要使用 docker exec 指令進入 container 來新增 index.php (在外部向執行中的 container 內部下指令，此時會呼叫 Container 內部的 shell 程式來執行你下的指令)

成功進入 container 後可以看到預設工作目錄就是 /var/www/html，這是因為官方在 image 上已經設定好了 (在 Dockerfile 中設定的 WORKDIR /var/www/html，詳情請參考官方提供的 Dockerfile )

<pre>
$ docker exec -it my-php-apache bash
root@08e5975c8a27:/var/www/html#
</pre>

接著就在 Apache web server 的根目錄 /var/www/html 下新增 index.php


`$ echo "<?php phpinfo(); ?>" > index.php`
`$ cat index.php`
`<?php phpinfo(); ?>`

接著輸入 exit 指令離開 container
<pre>
$ exit
</pre>


代表PHP可以正確執行，但是實際將專案放入資料夾中會發現，確實可執行但是少了許多的PHP 以及apache 的extension
所以，我們必須開始著手把缺少的extension加入到image中才可以讓專案正常的跑起來，接下來的範例將舉例把pdo mysql_pdo mysql mysql_li 這些extension以及apache urlrewrite mode加入到image中

重新打包docker image
首先，需要準備一個名為Dockerfile的文字檔，內容描述要在哪個image中加入哪些指令，舉例來說我們在/var/docker/ 這個資料夾中加入Dockerfile檔案，內容如下
<pre>
`FROM php:5.6-apache`
`RUN docker-php-ext-install mysqli pdo pdo_mysql mysql`
`RUN a2enmod rewrite`
</pre>
FROM 表示要以哪個docker image為基礎重新包中
RUN docker-php-install 表示要加入的php extension
RUN a2enmod rewrite 表示開啟apache的 url rewrite功能
檔案存檔後接下來透過終端機切換到這個檔案的目錄

`cd /var/docker/`