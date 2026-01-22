Создаем файл, где будет храниться учётка и пароль, с помощью которых мы получаем доступ:

nano /etc/samba/sambacreds

username=shara_user
password=qwerty123

Изменяем права папки:
chmod 600 /etc/samba/sambacreds

Добавляем строчку в nano /etc/fstab где:

//192.168.1.2/net_shara /home/user/общая cifs vers=3.0,credentials=/etc/samba/sambacreds,file_mode=0777,dir_mode=0777 0 0

192.168.1.2 ip сетевого ресурса

net_shara имя сетевого ресурса

/home/user/общая это папка, куда будет монтироваться сетевой ресурс

file_mode=0777 права на файлы (rwx для всех)

dir_mode=0777 права на директории (rwx для всех)
