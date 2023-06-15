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



