使用基本 Docker 指令建立 PHP + Apache 環境

建立並執行 container
接著使用 docker run 指令來建立並執行 container，下面是參數說明：

--name my-php-apache：設定 container 名稱為 my-php-apache
-d：container 在背景執行
-p 8000:80：指定一個 port，host 對外開 8000 port，container 對內開 80 port
php:7.1-apache：使用 PHP 官方在 Docker Hub 上提供的 7.1-apache tag 的 image
<pre>
$ docker run --name my-php-apache -d -p 8000:80 php:7.1-apache
08e5975c8a279087db637782181f458cad2a10d5086454b418301de387c1ceb8
</pre>

確定 container 是否成功執行
使用 docker ps 指令來確定 container 是否成功執行 (查看正在執行的 container 狀態)

<pre>
$ docker ps
CONTAINER ID   IMAGE            COMMAND                  CREATED          STATUS          PORTS                  NAMES
08e5975c8a27   php:7.1-apache   "docker-php-entryp..."   11 seconds ago   Up 10 seconds   0.0.0.0:8000->80/tcp   my-php-apache
</pre>

