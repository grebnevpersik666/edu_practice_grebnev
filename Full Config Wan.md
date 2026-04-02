# Отчет по практической работе "Config WAN"
Выполнил:Гребнев Егор Андреевич
Группа 9СА-324к

# Часть 1:База 
# Шаг 1
Собрана топология согласно схеме, каждому маршрутизатору присвоен IP-адрес.
<img width="554" height="232" alt="image" src="https://github.com/user-attachments/assets/3b083ca8-8bf2-4cfc-8bae-e332cfa44ead" />

Рис. 1

# Шаг 2
# Настройка Р1
<img width="554" height="300" alt="image" src="https://github.com/user-attachments/assets/0503c799-f2c2-45ab-a6e5-75e704f1385d" />

Рис. 2

По такому же принципу настраиваются все остальные маршрутизаторы.

# Часть 2:Настройка инкапсуляции РРР и аутентификации
# Шаг 1
Настраиваем маршрутизаторы, выбираем конфигурацию и делаем настройку на Р3 и Р1973
<img width="452" height="227" alt="image" src="https://github.com/user-attachments/assets/3f309013-53e1-4e37-b758-4cb9677082a2" />
<img width="554" height="283" alt="image" src="https://github.com/user-attachments/assets/aa873a81-83d1-431a-af9a-e615fb1080af" />

Рисунки 3, 4

Используем лоигны и пароли(рис 4)
На Р3 и Р1973 на последовательных интерфейсах включена инкапсуляция РРР, настроена взаимная аутентификация CHAP.

# Часть 3:Настройка OSPFv2
# Шаг 1, 2, 3
Настраиваем протокол динамической маршрутизации OSPFv2 между R1, R2, R3
<img width="462" height="224" alt="image" src="https://github.com/user-attachments/assets/33bedca3-1f97-46c5-9271-e17f0c139a79" /> <img width="477" height="295" alt="image" src="https://github.com/user-attachments/assets/c6d50669-068e-4074-8592-9119d82200b1" /> <img width="554" height="248" alt="image" src="https://github.com/user-attachments/assets/857f22dd-aff6-40b3-8a86-9a0ad14f4c0b" />

Рисунки 5, 6, 7

OSPFv2 запущен на всех трех маршрутизаторах. Р2 имеет приоритет 100 и является DR, на Р3 добавлен маршрут по умолчанию.

# Часть 4:Настройка BGP
# Шаг 1-6
Между Р3 и Р1973 установлено eBGP-соседство, все необходимые объявленные сети присутствуют.

<img width="447" height="101" alt="image" src="https://github.com/user-attachments/assets/942af700-f643-4b5d-9c65-cc56e40aa1b8" />

Рисунок 8

<img width="512" height="138" alt="image" src="https://github.com/user-attachments/assets/dc764fb1-08fd-4c7c-af21-b080a8c26d03" />

Рисунок 9

# Часть 5:Лицензия
# Шаг 1-5
Активируем лицензию

<img width="503" height="336" alt="image" src="https://github.com/user-attachments/assets/46438462-abe6-4d04-91d1-bcda2127acb0" />

Далее подтверждаем лицензионное соглашение (yes/no), перезагружаем маршутизатор.

# Часть 6:Настройка DHCP-ретранслятора
# Шаг 1:Настройка IP
<img width="554" height="360" alt="image" src="https://github.com/user-attachments/assets/8bfc84e2-ad39-4366-9d2d-f35f897a3b96" />

Рисунок 10

# Шаг 2:Результат
После настройки PC0 успешно получает IP-адрес от DHCP-сервера:

<img width="642" height="244" alt="image" src="https://github.com/user-attachments/assets/ae812d66-f21e-42e4-862a-9aec53cc7cf8" />

Рисунок 11


# Шаг 2:Настройка DHCP
PC0 успешно получает IP-адрес из пула 10.1.1.100 - 10.1.1.200
На интерфейсе f0/0 Р1 добавлена команда, сервер настроен как DHCP сервер.

# Часть 7:Настройка IPv6 адреса(-ов)
Выставляем значения в Р1, Р2, Р3, Р1973,  дабы была взаимосвязь с IPv6, используем условия из документа.
Всем интерфейсам будет назначены глобальные и link-local адреса.

<img width="461" height="237" alt="image" src="https://github.com/user-attachments/assets/39f8e18f-9263-4bd9-bce3-4d6f7925de48" />

Рисунок 12 - Р1

<img width="326" height="235" alt="image" src="https://github.com/user-attachments/assets/581d28b0-50b3-4889-acbc-ef2e0a8ed3de" />

Рисунок 13 - Р2

<img width="348" height="296" alt="image" src="https://github.com/user-attachments/assets/29cc48e9-0239-4c5c-a179-eec2a084dbad" />

Рисунок 14 - Р3

<img width="394" height="249" alt="image" src="https://github.com/user-attachments/assets/8f20a236-7050-4785-b7db-892d24cfe0e9" />

Рисунок 15 - 1973

# Часть 8:Настройка OSPFv3

Настраиваем динамическую маршрутизацию для IPv6 на Р1, Р2, Р3(в пример возьмем Р1, остальная настройка будет находиться в другой папке тк слишком много информации)

<img width="269" height="97" alt="image" src="https://github.com/user-attachments/assets/f0b9c9bb-4f3f-45d1-951a-d114c6d15132" />

Рисунок 16

OSPFv3 настроен на всех трех маршрутизаторах. Интерфейс f0/0 на Р1 исключен из OSPFv3, на Р3 добавлен маршрут по умолчанию.

# Часть 9:EIGRPv6

Настраиваем между Р3 и Р1973

<img width="250" height="448" alt="image" src="https://github.com/user-attachments/assets/cbd53398-99c3-4793-9901-9b0e5fdc5b76" />

Рисунок 17 

<img width="335" height="425" alt="image" src="https://github.com/user-attachments/assets/655b7a46-9e4e-476f-a2de-8a8491fb67ef" />

Рисунок 18

EIGRPv6 запущен между Р3 и Р1973. Р1973 объявляет свою loopback-сеть и распространяет маршрут по умолчанию.

# Заключение
В ходе выполнения работы были настроены:
1. IP-адресация на маршрутизаторах
2. Инкапсуляция РРР с CHAP
3. Динамическая маршрутизация OSPFv2 и v3
4. Внешний протокол BGP между Р3 и Р1973
5. DHCP-ретранслятор лдля клиентов и удаленной подсети
6. EIGRPv6 для обмена маршрутами IPv6


   Все протоколы функционируют корректно, cвязанность между сегментами сети обеспечена.

<img width="1079" height="501" alt="image" src="https://github.com/user-attachments/assets/cbfabce3-80f8-4020-bbc8-17677314c6fc" />



# Конфигурация устройств
<details>
<summary>Конфигурация R1</summary>   

```
R1#en
R1#conf 
Configuring from terminal, memory, or network [terminal]? conf 
?Must be "terminal", "memory" or "network"
R1#
R1#
R1#en
R1#en
R1#show run
Building configuration...

Current configuration : 1100 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R1
!
!
!
!
!
!
!
!
ip cef
ipv6 unicast-routing
!
no ipv6 cef
!
!
!
!
license udi pid CISCO2811/K9 sn FTX1017KZN4-
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface FastEthernet0/0
 ip address 10.1.1.1 255.255.255.0
 ip helper-address 10.23.23.100
 ip ospf 100 area 1
 duplex auto
 speed auto
 ipv6 address FE80::1 link-local
 ipv6 address 2001:10:10:10::/64 eui-64
 ipv6 ospf 100 area 1
!
interface FastEthernet0/1
 ip address 10.12.12.1 255.255.255.0
 ip ospf 100 area 0
 duplex auto
 speed auto
 ipv6 address 2001:10:12:12::1/64
 ipv6 ospf 100 area 0
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 100
 router-id 0.0.0.1
 log-adjacency-changes
 network 10.1.1.0 0.0.0.255 area 1
 network 10.12.12.0 0.0.0.255 area 0
!
ipv6 router ospf 100
 router-id 0.0.0.1
 log-adjacency-changes
!
ip classless
ip route 0.0.0.0 0.0.0.0 10.12.12.2 
!
ip flow-export version 9
!
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end

```
</details>

<details>
<summary>Конфигурация R2</summary>   
   
```
R2#sh run
Building configuration...

Current configuration : 1043 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R2
!
!
!
!
!
!
!
!
ip cef
ipv6 unicast-routing
!
no ipv6 cef
!
!
!
!
license udi pid CISCO2811/K9 sn FTX101723Y3-
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface FastEthernet0/0
 ip address 10.23.23.2 255.255.255.0
 ip ospf priority 100
 ip ospf 100 area 23
 duplex auto
 speed auto
 ipv6 address 2001:10:23:23::2/64
 ipv6 ospf 100 area 23
!
interface FastEthernet0/1
 ip address 10.12.12.2 255.255.255.0
 ip ospf priority 100
 ip ospf 100 area 0
 duplex auto
 speed auto
 ipv6 address 2001:10:12:12::2/64
 ipv6 ospf 100 area 0
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 100
 router-id 0.0.0.2
 log-adjacency-changes
 network 10.23.23.0 0.0.0.255 area 23
 network 10.12.12.0 0.0.0.255 area 0
!
ipv6 router ospf 100
 router-id 0.0.0.2
 log-adjacency-changes
!
ip classless
!
ip flow-export version 9
!
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end

```
</details>

<details>
<summary>Конфигурация R3</summary>

```
R3>en
R3#sh run
Building configuration...

Current configuration : 1973 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R3
!
!
!
!
!
!
!
!
no ip cef
ipv6 unicast-routing
!
no ipv6 cef
!
!
!
username R1973 password 0 cisco123
!
!
license udi pid CISCO2911/K9 sn FTX1524QZ9H-
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface Loopback3
 ip address 3.3.3.3 255.0.0.0
 ipv6 address 2001:3:3:3::3/64
 ipv6 eigrp 100
 ipv6 ospf 100 area 23
!
interface Loopback33
 ip address 33.33.33.33 255.0.0.0
 ip ospf 100 area 23
 ipv6 address 2001:33:33:33::33/64
 ipv6 eigrp 100
 ipv6 ospf 100 area 23
!
interface GigabitEthernet0/0
 ip address 10.23.23.3 255.255.255.0
 ip ospf 100 area 23
 duplex auto
 speed auto
 ipv6 address 2001:10:23:23::3/64
 ipv6 eigrp 100
 ipv6 ospf 100 area 23
!
interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Serial0/0/0
 ip address 30.30.30.3 255.255.255.0
 encapsulation ppp
 ppp authentication chap
 ppp chap hostname R3
 ppp chap password cisco123
 ipv6 address 2001:30:30:30::3/64
 ipv6 eigrp 100
 clock rate 2000000
!
interface Serial0/0/1
 no ip address
 clock rate 2000000
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 100
 router-id 0.0.0.3
 log-adjacency-changes
 network 10.23.23.0 0.0.0.255 area 23
 network 3.0.0.0 0.255.255.255 area 23
 network 33.0.0.0 0.255.255.255 area 23
 default-information originate
!
router bgp 3
 bgp log-neighbor-changes
 no synchronization
 neighbor 30.30.30.197 remote-as 1973
 network 10.23.23.0 mask 255.255.255.0
 network 3.0.0.0
 network 33.0.0.0
!
ipv6 router ospf 100
 router-id 0.0.0.3
 default-information originate
 log-adjacency-changes
!
ipv6 router eigrp 100
 no shutdown 
!
ip classless
!
ip flow-export version 9
!
ipv6 route ::/0 2001:30:30:30::1973
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end

```
</details>

<details>
<summary>Конфигурация R1973</summary>

```
R1973>en
R1973#sh run
Building configuration...

Current configuration : 1375 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R1973
!
!
!
!
!
!
!
!
no ip cef
ipv6 unicast-routing
!
no ipv6 cef
!
!
!
username R3 password 0 cisco123
!
!
license udi pid CISCO2911/K9 sn FTX15245083-
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface Loopback0
 ip address 197.197.197.197 255.255.255.0
 ipv6 address 2001:197:197:197::197/64
 ipv6 eigrp 100
!
interface GigabitEthernet0/0
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Serial0/0/0
 ip address 30.30.30.1 255.255.255.0
 encapsulation ppp
 ppp authentication chap
 ppp chap hostname R1973
 ppp chap password cisco123
 ipv6 address 2001:30:30:30::1973/64
 ipv6 eigrp 100
!
interface Serial0/0/1
 no ip address
 clock rate 2000000
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
router bgp 1973
 bgp log-neighbor-changes
 no synchronization
 neighbor 30.30.30.3 remote-as 3
 network 197.197.197.0
!
ipv6 router eigrp 100
 no shutdown 
!
ip classless
ip route 0.0.0.0 0.0.0.0 30.30.30.3 
!
ip flow-export version 9
!
ipv6 route ::/0 2001:30:30:30::3
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end

```
</details>
