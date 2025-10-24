Образ клонзилы:
http://10.11.128.115/doc/ICL-pc/clonezilla-live-3.1.1-27-amd64.iso

* С помощью [usbit.zip](http://10.11.128.115/doc/ICL-pc/usbit.zip) делаем из этого загрузочную флешку http://10.11.128.115/doc/ICL-pc/clonezilla-live-3.1.1-27-amd64.iso

    * Для ПК/моноблока/ноута (Альт) скачиваем (образ на 80 Gb) http://10.11.128.115/doc/ICL-pc/2024-06-27-img-altmed.zip

      md5sum **d8128677eb414756dc2810a48ebf095b**

* Распаковываем и расшариваем

* Натравливаем CloneZilla на каталог, в котором лежит каталог с распакованным бэкапом. Например: \\myserver\share\icl-pc\(куча непонятных файлов), то в CloneZilla нужно указывать путь к каталогу share

Перед восстановлением образ необходимо распаковать. 
Перед воcстановлением убедиться что образ скачали нужного размера.

![image](https://user-images.githubusercontent.com/71089228/216057314-5511f220-0025-4545-b3e8-988853a4721c.png)

<details>
<summary>В случае когда восстанавливаем образ с подключенного диска</summary>

![image](https://user-images.githubusercontent.com/71089228/216057426-908eba03-2edb-439a-bd4a-55fefe109240.png)

![image](https://github.com/Maiones/wiki/assets/71089228/e4805b8e-5b8f-466d-899f-3dbdb05ab491)

![image](https://github.com/Maiones/wiki/assets/71089228/0f543fb0-63b1-4a77-90a6-76ebbbda023c)

![image](https://github.com/Maiones/wiki/assets/71089228/81155fb1-9e63-455f-8b3d-2ba10b8f8d9e)

![image](https://github.com/Maiones/wiki/assets/71089228/b9a2b939-5012-4767-ae86-48bcf828665f)

</details>

<details>
**<summary>Если образ находится на другом компе, восстанавливаем по ssh.</summary>**

Ip компа, на котором расшарена сетевая папка, в которой лежит образ:

![image](https://user-images.githubusercontent.com/71089228/216060012-e7aa7889-848f-4a77-b0a9-7cf083b431aa.png)

![image](https://user-images.githubusercontent.com/71089228/216057566-7c1fb1d8-8f04-4df7-a908-60ecbcc1b3a1.png)

![image](https://user-images.githubusercontent.com/71089228/216060047-e26e8f35-08a6-455a-a063-fb135dfbbf61.png)

Имя пользователя с правами для доступа:

![image](https://user-images.githubusercontent.com/71089228/216060143-70624d62-0bbf-4062-9d4b-bd86d827407f.png)

Путь к образу:

![image](https://user-images.githubusercontent.com/71089228/216058259-e583bf24-63ee-464c-9c85-f14b0b9e4115.png)

![image](https://user-images.githubusercontent.com/71089228/216060386-dd51eee4-4ad8-410e-9c4c-2df82dab0b3c.png)

Принимаем отпечаток ключа и вводим пароль от пользователя с правами, **символы отображаться не будут!**

Если все ок, то отобразится путь.

![image](https://user-images.githubusercontent.com/71089228/216063762-8be487e2-9b48-4920-b5d2-724952f32abe.png)

![image](https://user-images.githubusercontent.com/71089228/216060972-4e3b6fd2-c8c6-4986-8467-be6f4ab4ee3f.png)

![image](https://user-images.githubusercontent.com/71089228/216057491-bc358cd2-b968-404d-a709-209e005a9364.png)

</details>

Проверяем образ на ошибки.

![image](https://user-images.githubusercontent.com/71089228/216064563-34c731e4-3c93-4068-9fce-6974da6b948f.png)

В версиях клон зилы 3.1.1-27 и выше появилась возможность восстановить образ на весь размер диска (если размер образа меньше, чем размер диска).

<img width="998" height="407" alt="image" src="https://github.com/user-attachments/assets/52ac8d0e-12c4-4b0d-a0b3-9c941ba80cc4" />

После завершения компьютер выключится: 

![image](https://user-images.githubusercontent.com/71089228/216062041-02e18113-596c-40cf-b2e6-489080f95155.png)

Начинаем:

![image](https://user-images.githubusercontent.com/71089228/216064938-8e296a6b-1e49-42c9-b799-5c795b7ae342.png)

Процесс идет:

![image](https://user-images.githubusercontent.com/71089228/216065042-3b0f7877-502b-4467-876d-1e3b0b569412.png)

Соглашаемся (1-2 раза):

![image](https://user-images.githubusercontent.com/71089228/216066244-df3b5ab9-a2f6-45d0-9ece-2454c64cd8ec.png)


Данная ошибка говорит о том, что диск для восстановления маленький и нужно будет его поменять:

**Destination** - используемый (107.3 GB)

**Source** - который требуется (240.0 GB)

![216062359-d79de93c-59c1-4ebe-b590-5697a19a6ee2](https://user-images.githubusercontent.com/71089228/216065464-09b4bd44-149e-4f95-a965-159928aeb5e0.png)


