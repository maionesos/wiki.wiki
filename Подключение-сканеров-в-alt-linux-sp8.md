**Если сканер не отображается в системе через программу simple-scan, то для начала пробуем запустить его из терминала под рутом:**

<pre>
# simple-scan
</pre>

В случае если сканер отобразился и работает, то нужно добавить права на запуск для пользователя, после чего перезаходим в учетную запись:

<pre>
# usermod -a -G scanner "пользователь"
# usermod -a -G lp "пользователь"
</pre>

**Далее в качестве примера используется сканер Kyocera FS-1120MFP**

Для установки некоторых сканеров необходимо добавить драйверы для сканирования, найти их можно на сайте производителя:
https://www.kyoceradocumentsolutions.co.za/en/support/downloads.name-L3phL2VuL21mcC9GUzExMjBNRlA=.html

Здесь видим драйвер для принтера и скана, качаем для скана и распаковываем его:

![image](https://user-images.githubusercontent.com/71089228/232000036-cd411772-002d-4ba5-95b1-7ff3ffde175f.png)

Файлы сканера представлены для разных архитектур, нам нужна x86_64.
Установка расширения пакетов .rpm производится так: 

<pre>
# apt-get install /путь_до_каталога/kyocera_1120mfp/kyocera-sane-1.1-0228.x86_64.rpm
</pre>

![image](https://user-images.githubusercontent.com/71089228/232001825-7abf6b46-133a-4f11-95cb-991a2d857fe6.png)

Готово, после перезапуска принтера он должен сканировать. 
Для иных сканеров могут потребоваться иные способы установки и настройки, но суть примерна такая же: найти драйвер и установить, проверить, вернуться к тому - добавлены ли пользователю права на сканирование. 

## Настройка сетевого сканирования

Имеем ПК_1 10.10.238.X со сканером, подключенным по usb, все работает.

Имеем ПК_2 10.10.238.XX, на котором тоже хотим сканировать с этого сканера.

**На ПК_1:**

Устанавливаем нужный пакет и добавляем подсеть в конфиг:

<pre>
env -i apt-get install sane-server
echo 10.10.238.0/24 >> /etc/sane.d/saned.conf
</pre>

У нас файлы устройств сканеров в /dev/bus/usb/ создаются с группой lp, поэтому меняем .service файл:

<pre>
sed -i 's/Group=.*/Group=lp/' /lib/systemd/system/saned.service
</pre>

Устраняем багу saned (Ошибка сегментирования):

<pre>
sed -i 's%Group=lp%Group=lp\nEnvironment="HOME=/root"%' /lib/systemd/system/saned.service
sed -i 's/User=.*/User=root/' /lib/systemd/system/saned.service
</pre>

Делаем службу saned активной:

<pre>
systemctl daemon-reload
systemctl enable saned.socket
systemctl start saned.socket
</pre>

**На ПК_2:**

Добавляем адрес ПК_1, чтобы настроить скан:

<pre>
echo 10.10.238.X >> /etc/sane.d/net.conf
</pre>

Перепроверяем что модуль net есть в этом файле:

<pre>
grep --color net /etc/sane.d/dll.conf
</pre>

Готово, можно проверять скан!