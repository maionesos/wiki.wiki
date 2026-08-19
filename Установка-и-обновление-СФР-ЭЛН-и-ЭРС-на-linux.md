<details>

<summary>Эксплуатация/Баги</summary>

(Актуально для ФСС ЭРС и остальных программ на той же платформе)

* В wine есть баг, из-за которого в АРМ ФСС/ЭРС и остальных программах на той же платформе, не видно доп панельки с кнопками Чтобы она появилась - нужно уменьшать ширину окна АРМ ФСС, пока панелька не появится.

* Если в Хранилище "Личные" нет сертификата ФСС, то такая ошибка:

<img width="819" height="608" alt="image" src="https://github.com/user-attachments/assets/d3da200f-e341-41b7-a40e-3396cd0a4d2b" />

</details>

<details>
<summary>Как установить СФР ЭЛН и ЭРС на linux c нуля.</summary>

***

**Скачиваем скрипт:**

Для альт линукс

https://github.com/maionesos/wiki/blob/master/fss_auto_install_3.sh

Для астра линукс (БД ругается на старую версию потому хотя на астре postgresql-11 :thinking:  )

https://github.com/maionesos/wiki/blob/main/fss_auto_install_astra.sh

Скрипт для астры требует наличие скачанного ФСС в загрузках! 

***

В свойствах скрипт отмечаем - **запуск в качестве программы**

![image](https://user-images.githubusercontent.com/71089228/225686204-4cb1d0c6-9e46-4cf9-94ab-d076ffaccebf.png)

В терминале из рута открываем его и следуем инструкциям (скрипт устанавливает ПО для текущего пользователя):
<pre>
# /путь_до_скрипта/fss_auto_install_3.sh
</pre>


**В wine-10.10.6-eter0.M80P.1 логика изменилась, теперь скрипт качает выбранную ФСС программу и выводит окно с её установкой!**


</details>

<details>
<summary>Как обновить СФР ЭЛН и ЭРС на linux.</summary>

Переходим на сайт https://lk.fss.ru/eln.html и скачиваем новую версию программы (**обязательно 64bit**)

**ВНИМАНИЕ! Все действия по обновлению выполняются от учетной записи пользователя.**
Запустить установку программы:
<pre>
$ WINEPREFIX=~/.wine.fss winetricks uninstaller
</pre>
Либо другой командой:
<pre>
$ WINEPREFIX=~/.wine.fss wine /путь_до_файла/новый_фсс.exe
</pre>

<img width="1122" height="471" alt="image" src="https://github.com/user-attachments/assets/cbc599bf-c95c-4a83-b465-4f9c5d25003a" />



![image](https://user-images.githubusercontent.com/71089228/214589890-994f2fea-c9d6-4e7b-a404-b96fe98abf49.png)

Выбираем новую версию ФСС (64 разрядности):

![image](https://user-images.githubusercontent.com/71089228/214590122-98b694ba-66c5-4848-91a2-21081d6767cd.png)

![image](https://user-images.githubusercontent.com/71089228/214590397-bfbfdd5a-660a-452c-9004-685c877af3c0.png)

![image](https://user-images.githubusercontent.com/71089228/214590433-861a89f1-70f3-4606-96cf-c8871cf830cc.png)

![image](https://user-images.githubusercontent.com/71089228/214590461-21ae5355-9602-4093-b844-5c8ca5863a74.png)

Убираем галку напротив **Установить**, если БД локальная, то оставляем localhost, если планируется подключение к другому адресу, то его нужно вписать в поле:

![image](https://user-images.githubusercontent.com/71089228/214590756-8c7f0d91-02f8-409a-b0c1-060cd50fa9e0.png)

Правильный ярлык для запуска ФСС должен содержать команду в свойствах: /usr/bin/run_fss.sh

Новый ярлык после обновления ФСС лучше удалить.

</details>

<details>
<summary>Добавление сертификата ФСС.</summary>

Для того, чтобы узнать точно откуда программа загружает сертификат ФСС, нужно ввести в терминале команду от рута:

<pre>
# cat /usr/bin/run_fss.sh
</pre>

Данная строчка и путь к ней в конце отображает место хранение и имя сертификата ФСС **/opt/certs/cert.cer**
Если имя сертификата будет отличаться от загружаемого, то его нужно поправить в текстовом редакторе (nano, vim).

![image](https://user-images.githubusercontent.com/71089228/231077276-33953913-8443-4d95-b6e5-dba342611e6d.png)

Заменить или добавить сертификат можно командой, после чего нужно перезайти в программу:

<pre>
# cp /home/user/Загрузки/cert.cer /opt/certs/
</pre>

Если директории нет, её нужно создать:

<pre>
# mkdir /opt/certs/
</pre>


Закрываем окно и терминал после установки - **СФР Обновлен**!
</details>

<details>

<summary>Бекап и восстановление БД postgresql на линукс пк.</summary>
(Нельзя восстановить две БД с один именем для ЭЛН и ЭРС, нужно давать им разные имена.)

Восстанавливаем бекап БД с винды:

Делаем бекап новой БД на винде:
<pre>
cd C:\postgresql10\bin
pg_dump -p 5432 -U postgres -d fss > C:\fss_backup_new.sql
</pre>

Делаем бекап старой базы на линуксе (если она была):
<pre>
pg_dump -p 5433 -U postgres -d fss > /home/user/fss_backup_old.sql
</pre>

Удаляем старую базу
<pre>
psql -p 5433 -U postgres -c "DROP DATABASE fss;"
</pre>

Создаём пустую базу для восстановления
<pre>
psql -p 5433 -U postgres -c "CREATE DATABASE fss WITH ENCODING='UTF-8';"
</pre>

Восстанавливаем БД (лучше через скрипт установки СФР)
<pre>
psql -p 5433 -U postgres -d fss -f /tmp/fss_backup_new.sql 
</pre>

Точно так же, можно восстанавливать БД с линукса на линукс.

</details>