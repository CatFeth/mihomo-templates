# CatFeth's Mihomo-Templates

---
## Template *Quantum Direct*

⚫ All traffic -> Direct,
⚫ Routing for Russian Sites, IPs, ASNs and Apps,
⚫ Routing for many popular Sites, IPs, ASNs and Apps

---
## Template *Quantum Proxy* (Alternative version Q-Direct, less rules)

⚫ All traffic -> Proxy,
⚫ Routing for Russian Sites, IPs, ASNs and Apps

---
## Template *Quantum Direct & Quantum Proxy for 3X-UI*

These configurations include the default q-direct and q-proxy settings + special values to ensure the Clash configuration works properly in **[3X-UI-Pro](https://github.com/mozaroc/3x-ui-pro)**.

### Guide:

#### RU:
Для замены шаблона mihomo (clash) в инсталляции 3X-UI-Pro необходимо:
1. Скачать файл `q-direct-3x.yaml`, `q-direct-ios-3x.yaml` или `q-proxy-3x.yaml`, найти в секции `proxy-providers.sub.url` (строка №147 в `q-direct-3x.yaml` / `q-proxy-3x.yaml` или №144 в `q-direct-ios-3x.yaml`) значение `https://${DOMAIN}/${SUB_PATH}/${SUB_ID}?provider=1` и заменить `https://${DOMAIN}/${SUB_PATH}/${SUB_ID}` на URL вашей реальной подписки из 3X-UI-Pro (сохранив `?provider=1`).
2. На сервере, где установлен 3X-UI-Pro, заменить содержимое файла `/var/www/subpage/clash.yaml.tpl` на новый шаблон из п. 1.

#### EN:
To replace the mihomo (clash) template in a 3X-UI-Pro installation, you must:
1. Download `q-direct-3x.yaml`, `q-direct-ios-3x.yaml`, or `q-proxy-3x.yaml`, locate `proxy-providers.sub.url` (line 147 in `q-direct-3x.yaml` / `q-proxy-3x.yaml`, or line 144 in `q-direct-ios-3x.yaml`) containing `https://${DOMAIN}/${SUB_PATH}/${SUB_ID}?provider=1`, and replace `https://${DOMAIN}/${SUB_PATH}/${SUB_ID}` with the URL of your actual 3X-UI-Pro subscription (keeping `?provider=1`).
2. On the server where 3X-UI-Pro is installed, replace the contents of `/var/www/subpage/clash.yaml.tpl` with the new template from step 1.

---
## ASN

⚫ Rule-set Russian ASN
⚫ Rule-set CDN ASN

---
## Geo

⚫ Rule-set for domains & ip/cidr

---
## Thanks
**[Legiz](https://github.com/legiz-ru)** and **[Davoyan](https://github.com/Davoyan)**,
**[Skaat](https://github.com/skaat-mf)** and **[Leh](https://github.com/Inrd-sknrd)**