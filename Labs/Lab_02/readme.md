### Лабораторная работа №2. Просмотр таблицы MAC-адресов коммутатора 



###     Топология сети
![Топология](pic1.jpg)

###  	  Таблица адресации
![](pic2.png)

###      Задачи

    Часть 1. Создание и настройка сети
   
    Часть 2. Изучение таблицы МАС-адресов коммутатора



### Часть 1. Создание и настройка сети

   1. Подключим сеть в соответствии с топологией.

   ![](pic3.png)

   2. Настроим узлы ПК.
   
   3.  Выполним инициализацию и перезагрузку коммутаторов.

   4.  Настроим базовые параметры каждого коммутатора:
      
``` -switch2#show running-c
Building configuration...

Current configuration : 1240 bytes
!
version 12.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname switch2
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
!
no ip domain-lookup
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
 ip address 192.168.1.12 255.255.255.0
!
banner motd ^CZahodi!^C
!
!
!
line con 0
 password 7 0822404F1A0A
 login
!
line vty 0 4
 password 7 0822404F1A0A
 login
line vty 5 15
 login
!
!
!
!
end
```



### Часть 2. Изучение таблицы МАС-адресов коммутатора

1. Запишем МАС-адреса сетевых устройств:
   - Откроем командную строку на PC-A и PC-B и введём команду ipconfig /all.
   ```физические адреса адаптера Ethernet:
   MAC-адрес компьютера PC-A:
   MAC-адрес компьютера PC-B:
   ```
   - Подключимся к коммутаторам S1 и S2 через консоль и введём команду show interface F0/1 на каждом коммутаторе.
   ``` Откроем окно конфигурации:
   МАС-адрес коммутатора S1 Fast Ethernet 0/1:
   МАС-адрес коммутатора S2 Fast Ethernet 0/1:
   ```













Вопрос:
Назовите физические адреса адаптера Ethernet.
MAC-адрес компьютера PC-A:
MAC-адрес компьютера PC-B:
Закройте окно командной строки.
b.	Подключитесь к коммутаторам S1 и S2 через консоль и введите команду show interface F0/1 на каждом коммутаторе.
Откройте окно конфигурации
Вопросы:
Назовите адреса оборудования во второй строке выходных данных команды (или зашитый адрес — bia).
МАС-адрес коммутатора S1 Fast Ethernet 0/1:
МАС-адрес коммутатора S2 Fast Ethernet 0/1:


3. Назначим IP-адрес интерфейсу SVI на коммутаторе и включим интерфейс VLAN1:
   - S1(config)#interface vlan1
   - S1(config-if)#ip address 192.168.1.2 255.255.255.0
   - S1(config-if)#no shutdown 

4. Ограничим доступ через порт консоли с помощью пароля:
   - S1(config)#line con 0
   - S1(config-line)#logging synchronous -отключает разрыв строки сообщениями коммутатора
   - S1(config-line)#password class -установим пароль
   - S1(config-line)#login -включим вход по логину

5. Настроим каналы виртуального соединения для удаленного управления:
   - S1(config)#line vty 1
   - S1(config-line)#password class
   - S1(config-line)#login
   - S1(config-line)#transport input telnet

6. Назначьте компьютеру IP-адрес и маску подсети в соответствии с таблицей адресации.

 ![](pic4.png)
### Часть 3. Проверка сетевых подключений

1. Отобразим конфигурацию коммутатора:
```
S1#show run
Building configuration...

Current configuration : 1317 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname S1
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
!
no ip domain-lookup
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
!
banner motd ^C
Unauthorized access is strictly prohibited. ^C
!
!
!
line con 0
 password 7 0822404F1A0A
 logging synchronous
 login
!
line vty 0 4
 password 7 0822404F1A0A
 login
 transport input telnet
line vty 5 15
 login
!
!
!
!
end
```
2. В командной строке компьютера PC-A с помощью утилиты ping проверим связь сначала с адресом PC-A:
   ```
   -C:\>ping 192.168.1.10
   -Reply from 192.168.1.10: bytes=32 time=3ms TTL=128
   ```
   Далее из командной строки компьютера PC-A отправим эхо-запрос на административный адрес интерфейса SVI коммутатора S1.
 ```
   -C:\>ping 192.168.1.2
   -Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
```
4. Проверим удаленное управление коммутатором S1 по telnet из командной строки:

 ![](pic5.png)
   

   

   








