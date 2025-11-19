# **ОЧЕНЬ ВАЖНОЕ ПОЯСНЕНИЕ!**  
  
Для работы определенных зарубежных соцсетей и некоторых других сайтов **НЕОБХОДИМО** получать **НЕ**заблокированные IP адреса их серверов.  
В ином случае **НИКОГДА** не получится зайти при любой работающий стратегии для [nfqws-keenetic](https://github.com/Anonym-tsk/nfqws-keenetic), [youtubeUnblock](https://github.com/Waujito/youtubeUnblock), [zapret](https://github.com/bol-van/zapret) и других похожих решений.  

***

**Как получить доступные IP?**  
1. Использовать DNS сервера которые всегда отдают незаблокированные IP адреса (можно только к определенным доменам);
2. Прописать в хост (hosts) на используемом устройстве (роутере, телефоне или компьютере) незаблокированные IP адреса к определенным доменам.

Далее будут показаны примеры на скриншотах для лучшего понимания. По схожему принципу можно это делать и в других роутерах или системах.

***

# 1. Использование DNS

## 1.1 На примере Keenetic/Netcraze 

Чтобы их использовать зайдите в `Интернет-фильтры` → `Настройка DNS` → `Добавить сервер`

<img alt="1" src="https://github.com/user-attachments/assets/77fef63e-b5f1-4e80-a4bd-26772c2a8eac" />  

Выберите по желанию `Тип сервера DNS`, например `DNS-over-HTTPS` или `DNS-over-TLS`.  
Ещё можно `По умолчанию`, но ТОЛЬКО при условии, что ваш интернет-провайдер не изменяет принудительно DNS ответы (это называется DNS spoofing):

<img alt="image" src="https://github.com/user-attachments/assets/cc6b3a85-4a45-4f1c-8c3c-a640874ce84d" />  

Как правило, эти DNS сервера отдают незаблокированные IP адреса, но только тестирование поможет выявить какой из них точно Вам подходит:
| DNS           | Адреса                                                                 |
|--------------------|--------------------------------------------------------------------------------------|
| **[OpenNameserver.org](https://opennameserver.org)** | `https://ns1.opennameserver.org/dns-query 217.160.70.42 https://ns2.opennameserver.org/dns-query 213.202.211.221 https://ns3.opennameserver.org/dns-query 81.169.136.222` |
| **[Yandex DNS](https://dns.yandex.ru)**       | `https://common.dot.dns.yandex.net/dns-query tls://common.dot.dns.yandex.net 77.88.8.8 77.88.8.1`                       |
| **[LibreDNS](https://adguard-dns.io/kb/ru/general/dns-providers/#libredns)**       | `https://doh.libredns.gr/dns-query tls://dot.libredns.gr 88.198.92.222`                       |
| **[Control D](https://controld.com/free-dns?freeResolverType=unfiltered&helpPane=dns)**      | `https://freedns.controld.com/p0 p0.freedns.controld.com 76.76.2.0 76.76.10.0`                       |
| **[NextDNS](https://adguard-dns.io/kb/ru/general/dns-providers/#nextdns)**        | `https://dns.nextdns.io tls://dns.nextdns.io`                                   |
| **[Quad9](https://adguard-dns.io/kb/ru/general/dns-providers/#quad9-dns)**          | `https://dns.quad9.net/dns-query tls://dns.quad9.net 9.9.9.9 149.112.112.112`                           |
| **[Comodo Secure DNS](https://adguard-dns.io/kb/ru/general/dns-providers/#comodo-secure-dns)** | `8.26.56.26 8.20.247.20`                                                       |

Если ничего не подошло или не нравится из предложенного, можете попробовать другие DNS сервера [тут.](https://adguard-dns.io/kb/ru/general/dns-providers)  
После выбора DNS сервера пропишите к нему так же все домены для выбранной вами соцсети из списка ниже и нажмите `Сохранить`:

<img alt="3" src="https://github.com/user-attachments/assets/a533e857-86ee-4ab3-bcc2-3065f3573c82" />  

Причём на одно добавление только один домен! Это значит что Вам нужно сделать, как минимум, три добавления.

Instagram (запрещённая в РФ соцсеть компании Meta):
```
cdninstagram.com
```
```
instagram.com
```
```
facebook.com
```

Facebook (запрещённая в РФ соцсеть компании Meta):
```
facebook.com
```
```
facebook.net
```
```
fbcdn.com
```
```
fbcdn.net
```

X (Twitter):
```
twimg.com
```
```
twitter.com
```
```
x.com
```

Одно добавление должно выглядеть похожим образом:

<img alt="4" src="https://github.com/user-attachments/assets/52ce9f70-85a5-463c-bc18-6f2a948598c5" />  

**ОЧЕНЬ ВАЖНО!**  
Keenetic/Netcraze ограничен записями 8 DoH и 8 DoT (в сумме 16 записей), включая указания отдельных доменов. Чтобы обойти это ограничение, можете поставить AdGuard Home по [этой инструкции.](https://github.com/Internet-Helper/AdGuard-Home/wiki/1.-%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%BD%D0%B0-Keenetic)  
И если проверяете работоспособность через компьютер, то нужно дополнительно [скидывать DNS кэш](https://www.google.com/search?q=%D1%81%D0%BA%D0%B8%D0%BD%D1%83%D1%82%D1%8C+dns+%D0%BA%D1%8D%D1%88&oq=%D1%81%D0%BA%D0%B8%D0%BD%D1%83%D1%82%D1%8C+dns+&gs_lcrp=EgZjaHJvbWUqCAgBEAAYFhgeMgYIABBFGDkyCAgBEAAYFhgeMggIAhAAGBYYHjIICAMQABgWGB4yCggEEAAYgAQYogQyBwgFEAAY7wUyCggGEAAYgAQYogTSAQgzNjQ4ajBqMagCALACAA&sourceid=chrome&ie=UTF-8) после смены DNS сервера и закрытия браузера. Для телефонов обычно достаточно закрыть браузер или приложение и открыть заново.

## 1.2 На примере OpenWRT

