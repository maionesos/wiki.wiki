# Ввод альт линукса в домен Active Directory винды

### Ввод в домен скриптом (тестируется):

https://github.com/maionesos/wiki/blob/main/ad_domen.sh

### Пошаговый ввод в домен:

Добавить в dns-серверы и домен поиска в центре управления системой.

![image](https://github.com/Maiones/wiki/assets/71089228/2e12ad49-8bc3-4ae4-96c7-75ad4fb25992)


Прописать адрес домена и имя текущего линукс пк в /etc/hosts:

<pre>
10.14.193.5 мой.домен
127.0.0.1 medpc-f2cffff.мой.домен medpc-f2cffff
</pre>

Заменить конфиги в /etc/lightdm/lightdm.conf

<pre>
[Seat:*]
greeter-show-manual-login=true
#autologin-user = user
#autologin-user-timeout = 0
[SeatDefaults]
greeter-hide-users = false
</pre>

Если будет жаловаться, то отключаем или если домен с суффиксом domain.LOC или LOCAL:
<pre>
# systemctl disable --now avahi-daemon.service
</pre>

Перезагружаемся:
<pre>
# reboot
</pre>

Ввод в домен:
<pre>
# /usr/sbin/system-auth write ad мой.домен имя_лин_пк NetBIOS_имя_домена имя_пользователя пароль
</pre>

Файл-маркер чтобы обновы не трогали samba (проверяет salt):
<pre>
# touch /root/donttouchsamba.txt
</pre>

Установить sabma 4.9.18 + патченные gvfs с опцией без зависимостей (иначе ломаются сетевые папки):
<pre>
# apt-get install samba alterator-auth sssd-ad samba-common-tools task-auth-ad-sssd
# mkdir -p /tmp/gvfs-fixed/
# cd /tmp/gvfs-fixed/ 
# wget -nv --no-cache http://10.11.128.115/.pcstuff/gui/gvfs-fixed.tar.gz 
# tar xf ./gvfs-fixed.tar.gz 
# rpm -Uvh *.rpm --nodeps 
</pre>

Активируем службу:
<pre>
# systemctl enable --now smb
</pre>

Исправляем смену раскладки при авторизации (не переключает её):
<pre>
# mv /etc/X11/xinit/Xkbmap /etc/X11/xinit/Xkbmap.bak
# sed -i 's/caps_toggle,grp:switch/alt_shift_toggle/g' /etc/X11/xorg.conf.d/95-input-keyboard.conf
# sed -i 's/^#//g' /etc/X11/xorg.conf.d/95-input-keyboard.conf
</pre>

Перезагружаемся еще раз и проверяем вход под доменной учеткой.

## Вывод из домена с последующим добавлением:

При ошибке в  службе ssd:
Failed to initialize credentials using keytab [MEMORY:/etc/krb5.keytab]:Preauthentication failed. Unable to create GSSAPI-encryuthentication failed. Unable to create GSSAPI-encrypted LDAP connection.

Останавливаем службу sssd.
<pre>
systemctl stop sssd
</pre>

Двигаем старый крипто файл, содержащие представление службы и ее долгосрочный ключ:
<pre>
mv /etc/krb5.keytab /root/krb5.keytab.backup
</pre>

Удаляем файлы кэша для хранения пользовательской информации с пользователями SSSD / LDAP:
<pre>
rm -rf /var/lib/sss/db/*
</pre>

Вводим пк в домен снова.

Запускаем службу sssd.
<pre>
systemctl start sssd
</pre>

## Включение офлайн аутентификации:

Добавляем в /etc/sssd/sssd.conf
<pre>
[pam]
offline_credentials_expiration = 3
</pre>
<pre>
[domain/MYDOMEN.XXX]
cache_credentials = true
account_cache_expiration = 7
entry_cache_timeout = 14400
</pre>

Перезапускаем службу (или лин. пк)
<pre>
systemctl restart sssd
</pre>

# Ошибки
1) Не видны хранилища сертификатов пользователя - можно скопировать из хранилища user
<pre>
cp /var/opt/cprocsp/users/user/stores /var/opt/cprocsp/users/domen.user/stores
chown domen:domen -R /var/opt/cprocsp/users/domen.user/stores
chmod 775 /var/opt/cprocsp/users/domen.user/stores/my.sto
</pre>

2) Не открываются документы с разных серверных шар, именно MS Office в WPS
<pre>
Нужно добавить доменных пользователей в группу fuse
</pre>