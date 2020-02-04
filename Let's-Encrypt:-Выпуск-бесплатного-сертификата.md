В этом руководстве мы рассмотрим следующие моменты:
1. [Выпуск бесплатного SSL (https) сертификата для домена и его поддоменов (WildCard)](#user-content-1-Выпуск-ssl-сертификата-lets-encrypt)
2. [Настройки сервера Nginx для подключения сертификата](#user-content-2-Настройка-сервера)
3. [Проверка рейтинга сертификата](#user-content-3-Проверка-рейтинга-сертификата)
4. [Перевыпуск сертификата](#user-content-4-Перевыпуск-сертификата)

:warning: **Важно**
> Все примеры ниже рассчитаны для систем Debian/Ubuntu, но легко адаптируются под любую unix-систему. Если вы знаете явные отличия - будем рады видеть ваши правки.

## 1. Выпуск SSL сертификата Let's Encrypt
Для последующей удобной настройки и вызова команд, давайте создадим переменную указывающую на домен, для которого необходимо выпустить сертификат:
```
DOMAIN=example.com
```
Теперь перейдем в домашнюю папку и склонируем собственно Let's Encrypt бота, который сгенерирует файлы сертификата:

```bash
cd ~
git clone https://github.com/certbot/certbot
cd certbot
```

И собственно самое важное - запускаем генерацию сертификата для домена и всех его поддоменов:
```
./certbot-auto certonly --manual -d *.$DOMAIN -d $DOMAIN --agree-tos --manual-public-ip-logging-ok --preferred-challenges dns-01 --server https://acme-v02.api.letsencrypt.org/directory --register-unsafely-without-email --rsa-key-size 4096
```
На первом шаге бот предложит вам добавить TXT запись для вашего домена. И вам лучше согласится, иначе ничего не получится.
```
-------------------------------------------------------------------------------
Please deploy a DNS TXT record under the name
_acme-challenge.example.com with the following value:

qqiR_lsa2AjMfoVR16mH4UDbOxy_E02l0K1CNyz1RdI

Before continuing, verify the record is deployed.
-------------------------------------------------------------------------------
Press Enter to Continue
```
Скопируйте имя записи, и ее значение, добавьте через настройки DNS-записей в панеле хостинга обслуживающего ваш домен. После чего в консоли нажмите [Enter], и бот предложит вам добавить еще одну TXT запись, очень похожую на первую. После добавления 2-ой TXT записи, снова нажмите [Enter]. 

В итоге настройки DNS-записей у вас будут выглядеть приблизительно так:

![default](https://user-images.githubusercontent.com/12229982/51425780-9f963380-1bf1-11e9-80e4-dacc0c2cbf59.PNG)

:warning: **Важно**
> Внимательно выполните последовательность. Не жмите [Enter] до того момента пока не добавите TXT-запись. Иначе проверка не будет пройдена и сертификат не выпустится. Придется делать все заново.

Если все завершилось успешно - бот об этом скажет сообщением похожим на это:

```
Waiting for verification...
Cleaning up challenges

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/example.com/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/example.com/privkey.pem
   Your cert will expire on 2018-06-11. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot-auto
   again. To non-interactively renew *all* of your certificates, run
   "certbot-auto renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le
```

:clap: Если вы увидели это сообщение - поздравляем! Вы успешно выпустили сертификат для домена. Давайте теперь настроим https на сервере. В данном случае мы будем настраивать Nginx.

## 2. Настройка сервера

Возможно вы будете использовать SSL не на одном домене а на нескольких, мы подготовили для вас оптимальную конфигурацию для максимального рейтинга сертификата - `A+`. Будет удобно создать один конфиг-файл и подключать его в нужных нам поддоменах, и основном домене - одной строчкой.

Перейдите в директорию `/etc/nginx/snippets/` и создайте файл `ssl.conf`. Мы будем использовать встроенный редактор nano, вы же можете использовать любой который вам нравится.

```bash
nano /etc/nginx/snippets/ssl.conf
```

Вставьте туда содержимое:

```nginx
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:50m;
ssl_session_tickets on;

ssl_protocols TLSv1.2;
ssl_ciphers ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES256-SHA384;
ssl_ecdh_curve secp384r1;
ssl_prefer_server_ciphers on;

ssl_stapling on;
ssl_stapling_verify on;

add_header Strict-Transport-Security "max-age=15768000; includeSubdomains; preload";
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
```
Сохраните изменения, закройте файл. (Для nano сохранить изменения и закрыть файл можно сделать так: `Ctrl+X`, `Y`, `Enter`).

Дальше давайте создадим конфиг для подключения непосредственно файлов сертификата, чтобы потом использовать этот конфиг на основном домене и на любом из поддоменов.
Создайте папку `certs-config` в папке `/etc/nginx`. Мы будем туда складывать конфиги для всех доменов в будущем.

Создайте в этой папке файл `example.com.conf` со следующим содержимым (не забудьте заменить `example.com` на ваш домен):

```
ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
ssl_trusted_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
```

Сохраните файл.

Теперь, создав конфиг с параметрами, мы можем их использовать в своем виртуальном хосте.

### Пример конфигурации

```nginx
server {
    
    listen 80;
    listen 443 ssl;
    
    server_name example.com;

    include snippets/ssl.conf;   
    include snippets/certs/example.com;

    if ($scheme != "https") {
        return 301 https://$server_name$request_uri;
    }

    add_header Content-Type text/plain;
    return 200 "Hello, World!";
}
```

Все, сервер настроен. Перезапустите его.

```bash
service nginx restart
```

## 3. Проверка рейтинга сертификата

Откройте [SSL Labs](https://www.ssllabs.com/ssltest/) и введите свой домен. После окончания проверки, вы должны увидеть:

![default](https://user-images.githubusercontent.com/12229982/51426378-e2103e00-1bfa-11e9-87cd-adbc0a5d1631.PNG)

## 4. Перевыпуск сертификата

Нет способов автоматизировать проверку DNS, поэтому в момент X вы можете снова запросить новый сертификат через [Первый шаг](#user-content-1-Выпуск-ssl-сертификата-lets-encrypt). При этом все остальное остается без изменений. Вам уже не нужно создавать папки. Старый сертификат автоматически заменится новым. Все что вам останется сделать - это перезапустить Nginx.
Если вы знаете способ автоматического перевыпуска сертификата - ждем ваших правок!


***

> :star: Если вам помог данный материал - поставьте  гит-лайк вверху :)
>
> :dollar: Если вы богатенький буратино - [Поддержать DevTips](https://github.com/tihoho/devtips/wiki/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C-DevTips)