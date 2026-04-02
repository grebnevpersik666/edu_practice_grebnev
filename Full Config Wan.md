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

