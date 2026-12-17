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
   MAC-адрес компьютера PC-A: 00:0A:F3:46:29:E1
   MAC-адрес компьютера PC-B: 00:D0:FF:97:4E:6A
   ```
   - Подключимся к коммутаторам S1 и S2 через консоль и введём команду show interface F0/1 на каждом коммутаторе.
     
 ![](pic4.png)

   ``` 
   МАС-адрес коммутатора S1 Fast Ethernet 0/1: 00:01:c7:11:09:01
   МАС-адрес коммутатора S2 Fast Ethernet 0/1: 00:d0:97:49:5d:01
   ```

2. Просмотрим таблицу МАС-адресов до и после тестирования сетевой связи с помощью эхо-запросов: 
   - в привилегированном режиме EXEC введём команду show mac address-table
     
![](pic5.png) 

![](pic6.png)

 - в данном случае можно определить, что в таблице записаны mac адреса соседнего коммутатора, подключенного к гигабитному интерфейсу.

3.  Очистим таблицу МАС-адресов коммутатора S2 и снова отобразим таблицу МАС-адресов:
   - В привилегированном режиме EXEC введём команду clear mac address-table dynamic.
   - Снова быстро введём команду show mac address-table. - таблица содержит mac адрес соседнего коммутатора.
   - Через 10 секунд снова введём команду show mac address-table  - таблица содержит mac адрес соседнего коммутатора.

4. 






