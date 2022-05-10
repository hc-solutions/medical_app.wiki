## Запустить локально SOCKS прокси

```bash
ssh -C -N -p <port> -D 127.0.0.1:8080 jumpuser@82.146.36.9
```
_Скидывайте публичные ключи, чтобы получить доступ_

## Настроить прокси в браузере
Настройки для Firefox:

<img src="https://github.com/hc-solutions/medical_app/blob/412e708cd9649f3f75b6e7dea02494022f9c0576/docs/browser-socks.png" alt="Web browser proxy settings" width="512"/>

## Проверить
При открытии ```hc-solutions.ml``` и ```api.hc-solutions.ml``` в браузере вы должны попасть в staging среду