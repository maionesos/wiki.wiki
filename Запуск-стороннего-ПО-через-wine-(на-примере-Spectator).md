**Для работы Spectator требуется создать префикс х32 и установить mdac28 и jet40 с MS Office Excel**

(Требуемое ПО для других программ, запускаемых через wine, может отличаться)

Поочередно выполняем команды для в терминале от пользователя для создания префикса и установки необходимых компонентов:
<pre>
WINEPREFIX=~/.wine.spec WINEARCH=win32 wine wineboot
WINEPREFIX=~/.wine.spec winetricks mdac28
WINEPREFIX=~/.wine.spec winetricks jet40
echo disable > .wine.spec/.update-timestamp
</pre>

Префикс для программы создан, остается установить в него MS Office (берем 2007 х32), т.к. spectator выгружает доки в excel:

Запускаем установщик в префикс, выбираем setup.exe из папки с офисом:
<pre>
WINEPREFIX=~/.wine.spec winetricks uninstaller
</pre>

<img width="868" height="429" alt="image" src="https://github.com/user-attachments/assets/eb4a7eef-dceb-4df6-b93c-ddf96e4939a5" />


Саму папку spectator с программой помещаем по пути (вместо $USER вписать имя пользователя):

**/home/$USER/.wine/drive_c/**

Для того, чтобы запустить программу нужно создать значок запуска и указать в команде (вместо $USER вписать имя пользователя)

То есть он будет запускать _./Spectator.exe_ из директории которую мы указали _/d 'c:\spectator\'_

**env WINEPREFIX=/home/$USER/.wine.spec wine start /d 'c:\spectator\' ./Spectator.exe**

