Новая схема 

![image](https://github.com/diablo22813/SISA/assets/136726977/043ebb51-ae9f-4b21-af25-8b980888b2fb)

### **Схема**

![image](https://github.com/diablo22813/SISA/assets/136726977/03627e10-24d7-426c-9abd-9637ad430413)

![image](https://github.com/diablo22813/SISA/assets/136726977/00c78781-b095-4c97-b9b3-5a0982ae2249)

_**SRV–deb в самом конце**_

**Возможность пропускать через себя пакеты**

	* nano /etc/sysctl.conf

		* расскоментировать (удалить #) строку net.ipv4.ip_forward 1

### **Доступ по ssh для рута**

	* apt install openssh-server установка ssh или проверка того что он уже установлен

	* nano /etc/ssh/sshd_config

		* расскоментировать (удалить #) строку PerminRootLogin yes

	* systemctl restart ssh sshd

**### Добавление диска в репозитории**

Жмем Edit

![image](https://github.com/diablo22813/SISA/assets/136726977/ffdcdd80-c3cd-482e-9a08-a23517452d72)

![image](https://github.com/diablo22813/SISA/assets/136726977/c52bb09c-aef5-418e-9915-54427a06c953)

**### Настройка имени **

в nmtui 

![image](https://github.com/diablo22813/SISA/assets/136726977/877c76eb-6c57-4ebd-9521-e0379f9ede6e)

**### Адресация**

Для начала проверить имена интерфейсов.

Для этого нужно ввести ip a на линуксе.

	• ip a > показывает интерфейсы

Смотрим MAC-адрес интерфейса

Сверяемся с esxi (нажимаем на интерфейс сетевой карты и смотрим мак адрес)

![image](https://github.com/diablo22813/SISA/assets/136726977/7633e26f-9661-49f2-81e7-03de294b890c)

Сопоставляем мак адреса и смотрим в том же esxi название сегмента локальной сети (left, left-isp и т.д.)
В смотрим в таблицу в задании с ip адресами и запоминаем какому интерфейсу (ens256) дать ip.
Если нет соединений в nmtui, то надо добавить их командой

	• nmcli connection add type Ethernet ifname ens000

Дальше настраиваем соединения

	• nmtui

![image](https://github.com/diablo22813/SISA/assets/136726977/e9c6c2ca-bd2d-4625-b6dd-8a366f9f47c0)

Выбираем соединение и настраиваем адресацию

![image](https://github.com/diablo22813/SISA/assets/136726977/49906bcd-8c08-4fa3-be36-5a8d69faae08)

**### WEB-L**

![image](https://github.com/diablo22813/SISA/assets/136726977/608cfbde-c144-46f1-8c4f-bc2b49d76eb3)

**### WEB-R**

![image](https://github.com/diablo22813/SISA/assets/136726977/5e195b41-b6a2-4952-ae75-0738a878d446)

**### RTR-R**

![image](https://github.com/diablo22813/SISA/assets/136726977/002a12b9-1768-43eb-b6b3-97e77e5201b0)

**### RTR-L**

Добавить статический маршрут по умолчанию через 4.4.4.1 в nmtui

![image](https://github.com/diablo22813/SISA/assets/136726977/7f02f534-d2e3-48e0-81ad-1105659e6472)

![image](https://github.com/diablo22813/SISA/assets/136726977/42a72a82-c8dc-4034-801e-837b77379782)

![image](https://github.com/diablo22813/SISA/assets/136726977/71428390-bdbc-4964-94d0-4f69438f9ba4)

![image](https://github.com/diablo22813/SISA/assets/136726977/8a3cfda9-8135-4233-914a-4eb70c630568)

**### ISP**

![image](https://github.com/diablo22813/SISA/assets/136726977/0df1fb01-3a12-46b0-83a5-8b47570a6e36)

![image](https://github.com/diablo22813/SISA/assets/136726977/ffb2d50f-f4ef-4abe-a821-365bac8511b4)

![image](https://github.com/diablo22813/SISA/assets/136726977/3ca51957-3d24-4d24-b03e-a4a181f3a80a)

**### SRV**

ДНС должен прописаться сам, когда поднимется днс, но лучше самому добавить 192.168.200.200

![image](https://github.com/diablo22813/SISA/assets/136726977/1441838b-d418-4bf5-9807-7b9eb2c11524)

**### Firewalld**

**### RTR-L **

![image](https://github.com/diablo22813/SISA/assets/136726977/b844913f-6aed-4b26-a005-3efee8721fed)

![image](https://github.com/diablo22813/SISA/assets/136726977/fec97706-8c6c-472b-9fb1-4b14115539d1)

**### RTR-R **

![image](https://github.com/diablo22813/SISA/assets/136726977/4e9b54e1-204a-4089-95b0-461e80406e75)

**### Wireguard**

**### RTR-L**

![image](https://github.com/diablo22813/SISA/assets/136726977/b91def65-35e0-4b01-b44c-0a69e8ed6610)

**### RTR-R**

![image](https://github.com/diablo22813/SISA/assets/136726977/067fa6b7-9f69-4bf8-bc52-edab01c44835)

![image](https://github.com/diablo22813/SISA/assets/136726977/21fbe78a-87ee-4bc7-92e8-49901173f01c)

**### DNS**

**### ISP**

![image](https://github.com/diablo22813/SISA/assets/136726977/a90f385c-881b-44a9-873d-daa72d9d36fc)

![image](https://github.com/diablo22813/SISA/assets/136726977/85b61ec3-69c2-417e-975c-5027a2dce0ae)

**### SRV-Win**

![image](https://github.com/diablo22813/SISA/assets/136726977/c9361f9d-3f37-4b05-94e3-f1041fec435a)

![image](https://github.com/diablo22813/SISA/assets/136726977/8696f3da-8482-4658-95c5-68e9066d1e19)

**### NTP (Chrony)**

**### ISP**

![image](https://github.com/diablo22813/SISA/assets/136726977/101396cc-0a49-4c6c-85d9-2d208b60b362)

![image](https://github.com/diablo22813/SISA/assets/136726977/a363271f-ad1a-4e76-b3e9-5c3b35d952ed)

![image](https://github.com/diablo22813/SISA/assets/136726977/03b19c24-6da4-4670-98e7-3d4359ae732f)

**### CLI**

![image](https://github.com/diablo22813/SISA/assets/136726977/0418cf31-2d91-4fa8-889a-7a2e9f28375f)

**### SRV**

Отключить службу W32Time (служба времени windows time)

Server Manager > Tools > Group Policy Manager

![image](https://github.com/diablo22813/SISA/assets/136726977/1acd29df-6149-4460-80b1-29ebe0c76393)

![image](https://github.com/diablo22813/SISA/assets/136726977/5144c254-8e72-4491-9d5f-59493a8bf790)

![image](https://github.com/diablo22813/SISA/assets/136726977/afde7263-714e-4377-ad5c-524e9245d360)

![image](https://github.com/diablo22813/SISA/assets/136726977/7c160db1-3012-446b-8972-70a12c84a754)

**### WEB-L, WEB-R, RTR-L, RTR-R**

![image](https://github.com/diablo22813/SISA/assets/136726977/deb60799-e9c3-45f3-8ef7-064984f283c5)

![image](https://github.com/diablo22813/SISA/assets/136726977/bb73385d-084b-4926-b52c-ce6234ddd57f)

![image](https://github.com/diablo22813/SISA/assets/136726977/1a27e3a3-d88e-4b79-93cf-bdf7404945f6)

	• systemctl restart chrony

	• systemctl status chrony

	• chronyc sources  (если *, то время синхронизировалось, если ! – то ошибка)

![image](https://github.com/diablo22813/SISA/assets/136726977/086b8a80-85aa-457f-8999-7bcf0807d214)

	• timedatectl set-timezone Asia/Novosibirsk
	• date

**### CIFS**

**### SRV**

![image](https://github.com/diablo22813/SISA/assets/136726977/822e1cfa-7ab2-49db-9b76-a70936cb939c)

![image](https://github.com/diablo22813/SISA/assets/136726977/55e24d0b-ed97-4839-bb27-190a87ee1af9)

**### WEB-L, WEB-R**

![image](https://github.com/diablo22813/SISA/assets/136726977/7d5a9fa9-1fc2-4dad-b3ef-f03b91640bb1)

**### Docker**

**### WEB-L, WEB-R**

apt install nginx lynx

добавить .iso образ докера в виртуальную машину

	• mkdir /opt/docker

	• mount /dev/cdrom /mnt

	• cp /mnt/* /opt/docker/

	• cd /opt/docker

	• tar –xvf appdockerdemo.tar.gz

	• umount /mnt

	• dpkg -i containerd*

	• dpkg -i docker-*

	• docker info 

	• docker version

	• docker image load –i appdocker0.zip

	• docker image ls

	• docker run -d --restart unless-stopped appdocker0 Добавляет контейнер в автозапуск, если машины перезагрузилась

	• docker ps просмотр имени контейнера

	• docker container inspect %имя% узнать ip и порт контейнера

![image](https://github.com/diablo22813/SISA/assets/136726977/0722e028-1efa-4ceb-85d5-d3f9646b176a)

	• lynx http://[адрес контейнера]:[порт] проверка работы docker

**Настройка веб-сервера nginx**

![image](https://github.com/diablo22813/SISA/assets/136726977/bc80745d-a920-4beb-8b62-ab5b4ed5b678)

![image](https://github.com/diablo22813/SISA/assets/136726977/944925e9-52c0-42cc-8cc5-920bf017beb9)

![image](https://github.com/diablo22813/SISA/assets/136726977/15d65d42-b944-42ce-8619-5661b1a9c907)

**### CA**

**### SRV**

Добавить роли и компоненты > AD CA 

Далеедалеедалеедалеедалеедалеедалее до того момента когда спросят  

	• Enterprise или 

	• Standalone 

Выбираем стендалон, потом Root CA

Имя любое

Срок действия больше чем указано в задании (было 300 дней)

Ну и все

**### WEB-L, WEB-R**

![image](https://github.com/diablo22813/SISA/assets/136726977/11d1132e-f9e7-4594-9305-721df2d6efdd)

**### SRV DEBIAN**

	• Apt install network-manager chrony bind9 dnsutils bind9utils

**### Раздача IP адресов**

1.	apt-cdrom add

	apt-update

	apt install network-manager

	DNS внешний RTR-L

	Шлюз внутренний RTR-R

**### DNS bind9**

![image](https://github.com/diablo22813/SISA/assets/136726977/d11b7dcf-f763-4c97-a5c9-a6a64dc7fefc)

![image](https://github.com/diablo22813/SISA/assets/136726977/62c20312-7f2f-4f16-9523-51c4e5730f34)

**### Время Chrony**

![image](https://github.com/diablo22813/SISA/assets/136726977/c2d54eeb-4c35-4d1d-90be-41a8038a146b)

**### Share Samba**

![image](https://github.com/diablo22813/SISA/assets/136726977/57d045d0-57b2-4514-a814-f1075cd7e30d)





