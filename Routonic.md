# О сервисе
**Routonic** это безопасный, высокоскоростной прокси-сервис, который превосходит традиционные VPN, обеспечивая неограниченный доступ даже в тех местах, где традиционные VPN не работают.<br/><br/>
<img width="620" alt="Routonic-about" src="https://github.com/Routonic/VPN/assets/153769499/7aa7b8eb-ed33-426d-8482-2ed74e9ad444"><br/>_См. [Domain Fronting](https://en.wikipedia.org/wiki/Domain_fronting)_<br/>
<br/>Подключитесь к разным регионам, чтобы защитить свое соединение,<br/>скрыть свой IP-адрес и зашифровать свой интернет-трафик¹:
* 🌏 Азия<br/>
* 🌎 Америка<br/>
* 🌍 Европа<br/>

## Начало работы
* Отправьте сообщение [@RoutonicBot](https://t.me/RoutonicBot) в приложении Telegram;
* После успешной оплаты, выберите "Мои настройки";
* Добавьте сгенерированную ссылку в скачанное [клиент-приложение](https://github.com/Routonic/routonic.github.io/wiki/Routonic#%D1%80%D0%B5%D0%BA%D0%BE%D0%BC%D0%B5%D0%BD%D0%B4%D1%83%D0%B5%D0%BC%D1%8B%D0%B5-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F).

***

## Рекомендуемые клиент-приложения
### iOS / iPadOS / macOS

* [V2Box - V2ray Client](https://apps.apple.com/us/app/v2box-v2ray-client/id6446814690) <br/>[Инструкция](https://github.com/Routonic/routonic.github.io/wiki/Routonic#v2box---v2ray-client)

* [Shadowrocket](https://apps.apple.com/us/app/shadowrocket/id932747118) <br/>

### Android

* [V2Box - V2ray Client](https://play.google.com/store/apps/details?id=dev.hexasoftware.v2box) <br/>[Инструкция](https://github.com/Routonic/routonic.github.io/wiki/Routonic#v2box---v2ray-client)

### Windows

* [Nekoray](https://github.com/MatsuriDayo/nekoray/releases) <br/>[Инструкция](https://github.com/Routonic/routonic.github.io/wiki/Routonic#nekoray)

### Linux

* [Nekoray](https://github.com/MatsuriDayo/nekoray/releases) <br/>[Инструкция](https://github.com/Routonic/routonic.github.io/wiki/Routonic#nekoray)

***

## Инструкции
### Android / iOS / iPadOS / macOS
### V2Box - V2ray Client
<img width="234" alt="V2Box 1" src="https://github.com/Routonic/VPN/assets/153769499/d393933a-97df-4d25-bbd3-b5189e717bad"><br/>
**`Перейдите в меню "Configs";`** <br/><br/>
<img width="234" alt="V2Box 2" src="https://github.com/Routonic/VPN/assets/153769499/9b57815a-b46d-45eb-8b2d-950f6b374802"><br/>
**`Выберите "+" для добавления конфигурации, затем "Add Subscription";`** <br/><br/>
<img width="234" alt="V2Box 3" src="https://github.com/Routonic/VPN/assets/153769499/963e9bf5-9d94-472a-9b30-dee860aac4b2"><br/>
**`В поле URL вставьте сгенерированную ссылку в телеграм-боте и выберите "Add Subscribe";`** <br/><br/>
<img width="234" alt="V2Box 4" src="https://github.com/Routonic/VPN/assets/153769499/05152d83-04b4-41aa-904a-6e77d53d7da0"><br/>
**`Выберите регион подключения;`** <br/><br/>
<img width="234" alt="V2Box 5" src="https://github.com/Routonic/VPN/assets/153769499/cacb608c-67f1-4930-bf90-fceb88a5b50b"><br/>
**`Перейдите в меню "Home" и подключитесь с помощью слайдера "Slide to Connect".`** <br/><br/>

### Windows / Linux
### Nekoray
> **• Скачайте и распакуйте архив nekoray-windows64.zip, запустите nekoray.exe;**<br/>
**• При первом запуске, выберите ядро Xray;**<br/>

<img width="620" alt="Nekoray-add" src="https://github.com/Routonic/VPN/assets/153769499/e3f31013-12da-44ed-ad05-3844e7a26a93"><br/>
**`Скопируйте сгенерированную ссылку в телеграм-боте, выберите Сервер > Добавить профиль из буфера обмена;`**<br/><br/>
> **Nekoray поддерживает работу в двух режимах, Режим TUN и Режим системного прокси.**<br/><br/>
**•** Режим TUN подходит для приложений, которые не поддерживают прокси.<br/>Nekoray создает виртуальное сетевое устройство для перехвата и перенаправления сетевого трафика.<br/>(см. [Заметки](https://github.com/Routonic/routonic.github.io/wiki/Routonic#%D0%B7%D0%B0%D0%BC%D0%B5%D1%82%D0%BA%D0%B8))<br/><br/>
**•** Режим системного прокси подходит для приложений, совместимых с настройками системного прокси.<br/>Режим основан на встроенной поддержке прокси операционной системой.

**<br/>Режим TUN**
<br/><br/><img width="620" alt="Nekoray-add" src="https://github.com/Routonic/VPN/assets/153769499/1ea32c40-ee53-4032-a7eb-89b38f0ceaab"><br/>
**`Включите Режим TUN, затем Запустить;`**<br/><br/>
<img width="620" alt="Nekoray-stop" src="https://github.com/Routonic/VPN/assets/153769499/112ed176-d268-4c35-b23e-4510452b764c"><br/>
**`Чтобы остановить соединение, выберите Остановить, затем отключите Режим TUN.`**<br/>

**<br/>Режим системного прокси**
<br/><br/><img width="620" alt="Nekoray-add" src="https://github.com/Routonic/VPN/assets/153769499/4ecb4ba5-dd4b-43e8-ae36-9d1ffe76ce20"><br/>
**`Включите Режим системного прокси, затем Запустить;`**<br/><br/>
<img width="620" alt="Nekoray-stop" src="https://github.com/Routonic/VPN/assets/153769499/112ed176-d268-4c35-b23e-4510452b764c"><br/>
**`Чтобы остановить соединение, выберите Остановить, затем отключите Режим системного прокси.`**<br/><br/>

***

## Полезные ссылки
Используйте [ipleak.net](https://ipleak.net/) для определения своего ip-адреса. Воспользуйтесь Torrent Address detection для более подробной проверки ip-адреса.

## Заметки
При использовании Режима TUN в приложении Nekoray, в некоторых программах может понадобится выбрать нужный сетевый интерфейс, например, в торрент-клиенте qBittorrent. Для этого перейдите в Сервис > Настройки > Расширенные и выберите Сетевой интерфейс nekoray-tun.

***

1. Пользователю предоставляется 1,5TB трафика в месяц, по 500GB в каждом регионе.