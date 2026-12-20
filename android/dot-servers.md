# Android — DNS-over-TLS

Откройте **Настройки** → **Другие способы подключения** → **Частный DNS-сервер**. В поле **«Имя хоста провайдера DNS»** вставьте адрес выбранного сервера.

На других моделях Android названия и расположение пунктов могут отличаться. Нажмите на имя сервера в списке ниже — адрес скопируется, а рядом появится надпись «Скопировано». Затем вернитесь в настройки и вставьте адрес в поле имени хоста.

Выберите режим с **именем хоста** поставщика частного DNS и укажите один сервер из списка. Для стандартного режима Android указывайте только **имя хоста** — без `https://`, пути `/dns-query` и порта.


<style>
:root { color-scheme: dark; }
*, *::before, *::after { box-sizing: border-box; min-width: 0; }
html, body {
  width: 100% !important;
  max-width: 100% !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
  overflow-x: hidden !important;
}
body {
  background: #101827;
  color: #f4f7fb;
  font: 16px/1.55 -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}
.markdown-body, main, article, .container-lg, .wrapper {
  width: 100%;
  max-width: 900px;
  min-width: 0;
  margin-left: auto;
  margin-right: auto;
  padding-left: 14px;
  padding-right: 14px;
}
h1, h2, h3, p, li { max-width: 100%; overflow-wrap: anywhere; }
h1, h2, h3 { color: #f4f7fb; }
p, li { color: #d7e0eb; }
a { color: #8fc5ff; }
table {
  display: block;
  width: 100% !important;
  max-width: 100% !important;
  overflow: hidden !important;
  border-collapse: separate;
  border-spacing: 0;
  table-layout: fixed;
  color: #f4f7fb;
}
thead, tbody, tr { max-width: 100%; min-width: 0; }
th, td {
  min-width: 0 !important;
  max-width: 100%;
  padding: 10px;
  border: 1px solid #34465c;
  overflow-wrap: anywhere;
  word-break: break-word;
  white-space: normal;
}
th { background: #24364c; }
body .markdown-body table tbody tr td {
  background: #ffffff !important;
  color: #000000 !important;
}
body .markdown-body table tbody tr td p,
body .markdown-body table tbody tr td span:not(.copy-status) {
  color: #000000 !important;
}
body .markdown-body table tbody tr td .copy-host {
  color: #ffffff !important;
}
body .markdown-body table tbody tr td .copy-status {
  color: #55d68b !important;
}

pre, code { max-width: 100%; white-space: pre-wrap; overflow-wrap: anywhere; }
.copy-host {
  display: inline-flex !important;
  align-items: center;
  justify-content: center;
  width: auto !important;
  max-width: 100%;
  min-height: 38px;
  padding: 7px 12px;
  border: 1px solid #79b8ff;
  border-radius: 9px;
  background: linear-gradient(180deg, #365778 0%, #243d59 100%);
  color: #ffffff;
  font: inherit;
  font-size: .92rem;
  font-weight: 700;
  line-height: 1.35;
  overflow-wrap: anywhere;
  word-break: break-word;
  white-space: normal;
  text-align: left;
  box-shadow: 0 2px 0 #142235, inset 0 1px 0 rgb(255 255 255 / 13%);
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}
.copy-host:active {
  background: #42688e;
  transform: translateY(1px);
  box-shadow: 0 1px 0 #142235;
}
.copy-status {
  display: inline-block;
  margin-left: 7px;
  color: #55d68b;
  font-size: .85em;
  font-weight: 700;
}
@media (max-width: 640px) {
  body { font-size: 15px; }
  .markdown-body, main, article, .container-lg, .wrapper {
    padding-left: 11px;
    padding-right: 11px;
  }
  table, tbody { display: block; width: 100% !important; }
  thead { display: none; }
  tbody { display: grid; gap: 11px; }
  tr {
    display: grid;
    width: 100%;
    max-width: 100%;
    min-width: 0;
    overflow: hidden;
    border: 1px solid #344b63;
    border-radius: 13px;
    background: #ffffff !important;
  }
  td {
    display: block;
    width: 100% !important;
    max-width: 100%;
    min-width: 0 !important;
    padding: 10px 11px;
    border: 0;
    border-bottom: 1px solid #34465c;
    background: #ffffff !important;
  }
  td:last-child { border-bottom: 0; }
  td::before {
    display: block;
    margin-bottom: 5px;
    color: #000000 !important;
    font-size: .76rem;
    font-weight: 700;
    letter-spacing: .04em;
  }
  td:nth-child(1)::before { content: "СЕРВИС"; }
  td:nth-child(2)::before { content: "АДРЕС ДЛЯ КОПИРОВАНИЯ"; }
  td:nth-child(3)::before { content: "НАЗНАЧЕНИЕ"; }
  .copy-host {
    display: inline-flex !important;
    width: auto !important;
    max-width: 100%;
  }
  .copy-status { display: inline-block; margin: 5px 0 0 7px; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { transition: none !important; }
}
</style>

## Сетевые и универсальные резолверы

| Сервис | Имя хоста DoT | Назначение |
|---|---|---|
| malw.link | <button type="button" class="copy-host" data-copy="dns.malw.link" aria-label="Скопировать dns.malw.link">dns.malw.link</button><span class="copy-status" aria-live="polite"></span> | DNS с фильтрацией нежелательных доменов |
| Cloudflare Gateway | <button type="button" class="copy-host" data-copy="5u35p8m9i7.cloudflare-gateway.com" aria-label="Скопировать 5u35p8m9i7.cloudflare-gateway.com">5u35p8m9i7.cloudflare-gateway.com</button><span class="copy-status" aria-live="polite"></span> | Персональный DNS-адрес Gateway |
| Xbox-DNS | <button type="button" class="copy-host" data-copy="xbox-dns.ru" aria-label="Скопировать xbox-dns.ru">xbox-dns.ru</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| GeoHide DNS | <button type="button" class="copy-host" data-copy="dns.geohide.ru:8443" aria-label="Скопировать dns.geohide.ru:8443">dns.geohide.ru:8443</button><span class="copy-status" aria-live="polite"></span> | Указан нестандартный порт; стандартное поле «Частный DNS» Android обычно не позволяет задать порт |
| Comss.one | <button type="button" class="copy-host" data-copy="dns.comss.one" aria-label="Скопировать dns.comss.one">dns.comss.one</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| NullsProxy DNS | <button type="button" class="copy-host" data-copy="dns.nullsproxy.com" aria-label="Скопировать dns.nullsproxy.com">dns.nullsproxy.com</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| AstraCat | <button type="button" class="copy-host" data-copy="dns.astracat.ru" aria-label="Скопировать dns.astracat.ru">dns.astracat.ru</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |

## Резолверы с акцентом на конфиденциальность

| Сервис | Имя хоста DoT | Назначение |
|---|---|---|
| Digitale-Gesellschaft | <button type="button" class="copy-host" data-copy="dns.digitale-gesellschaft.ch" aria-label="Скопировать dns.digitale-gesellschaft.ch">dns.digitale-gesellschaft.ch</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| Digitale-Gesellschaft 2 | <button type="button" class="copy-host" data-copy="dns2.digitale-gesellschaft.ch" aria-label="Скопировать dns2.digitale-gesellschaft.ch">dns2.digitale-gesellschaft.ch</button><span class="copy-status" aria-live="polite"></span> | Альтернативный DNS |
| LibreDNS | <button type="button" class="copy-host" data-copy="dot.libredns.gr" aria-label="Скопировать dot.libredns.gr">dot.libredns.gr</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| UncensoredDNS Anycast | <button type="button" class="copy-host" data-copy="anycast.uncensoreddns.org" aria-label="Скопировать anycast.uncensoreddns.org">anycast.uncensoreddns.org</button><span class="copy-status" aria-live="polite"></span> | Anycast-адрес DNS |
| UncensoredDNS Unicast | <button type="button" class="copy-host" data-copy="unicast.uncensoreddns.org" aria-label="Скопировать unicast.uncensoreddns.org">unicast.uncensoreddns.org</button><span class="copy-status" aria-live="polite"></span> | Unicast-адрес DNS |
| SWITCH | <button type="button" class="copy-host" data-copy="dns.switch.ch" aria-label="Скопировать dns.switch.ch">dns.switch.ch</button><span class="copy-status" aria-live="polite"></span> | Академический DNS |
| Quad9 | <button type="button" class="copy-host" data-copy="dns.quad9.net" aria-label="Скопировать dns.quad9.net">dns.quad9.net</button><span class="copy-status" aria-live="polite"></span> | Защита от известных вредоносных доменов |
| RethinkDNS | <button type="button" class="copy-host" data-copy="basic.rethinkdns.com" aria-label="Скопировать basic.rethinkdns.com">basic.rethinkdns.com</button><span class="copy-status" aria-live="polite"></span> | Фильтрация по настройкам сервиса |
| Control D Unfiltered | <button type="button" class="copy-host" data-copy="p0.freedns.controld.com" aria-label="Скопировать p0.freedns.controld.com">p0.freedns.controld.com</button><span class="copy-status" aria-live="polite"></span> | Без фильтрации |
| Control D Malware | <button type="button" class="copy-host" data-copy="p2.freedns.controld.com" aria-label="Скопировать p2.freedns.controld.com">p2.freedns.controld.com</button><span class="copy-status" aria-live="polite"></span> | Фильтрация вредоносных доменов |

## Публичные и универсальные резолверы

| Сервис | Имя хоста DoT | Назначение |
|---|---|---|
| Google Public DNS | <button type="button" class="copy-host" data-copy="dns.google" aria-label="Скопировать dns.google">dns.google</button><span class="copy-status" aria-live="polite"></span> | Универсальный публичный DNS |
| OpenDNS | <button type="button" class="copy-host" data-copy="doh.opendns.com" aria-label="Скопировать doh.opendns.com">doh.opendns.com</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS Cisco OpenDNS |
| NextDNS | <button type="button" class="copy-host" data-copy="dns.nextdns.io" aria-label="Скопировать dns.nextdns.io">dns.nextdns.io</button><span class="copy-status" aria-live="polite"></span> | Настраиваемый DNS |
| Cloudflare | <button type="button" class="copy-host" data-copy="1dot1dot1dot1.cloudflare-dns.com" aria-label="Скопировать 1dot1dot1dot1.cloudflare-dns.com">1dot1dot1dot1.cloudflare-dns.com</button><span class="copy-status" aria-live="polite"></span> | Универсальный публичный DNS |
| Cloudflare Classic | <button type="button" class="copy-host" data-copy="cloudflare-dns.com" aria-label="Скопировать cloudflare-dns.com">cloudflare-dns.com</button><span class="copy-status" aria-live="polite"></span> | Универсальный публичный DNS |
| Cloudflare ODoH | <button type="button" class="copy-host" data-copy="odoh.cloudflare-dns.com" aria-label="Скопировать odoh.cloudflare-dns.com">odoh.cloudflare-dns.com</button><span class="copy-status" aria-live="polite"></span> | Oblivious DNS-over-HTTPS; это DoH-вариант, не стандартный DoT |
| Cloudflare Malware Filter | <button type="button" class="copy-host" data-copy="security.cloudflare-dns.com" aria-label="Скопировать security.cloudflare-dns.com">security.cloudflare-dns.com</button><span class="copy-status" aria-live="polite"></span> | Фильтрация вредоносных доменов |
| AdGuard DNS | <button type="button" class="copy-host" data-copy="dns.adguard-dns.com" aria-label="Скопировать dns.adguard-dns.com">dns.adguard-dns.com</button><span class="copy-status" aria-live="polite"></span> | Фильтрация рекламы и трекеров |
| AdGuard DNS Unfiltered | <button type="button" class="copy-host" data-copy="unfiltered.adguard-dns.com" aria-label="Скопировать unfiltered.adguard-dns.com">unfiltered.adguard-dns.com</button><span class="copy-status" aria-live="polite"></span> | Без фильтрации |
| Yandex DNS Basic | <button type="button" class="copy-host" data-copy="common.dot.dns.yandex.net" aria-label="Скопировать common.dot.dns.yandex.net">common.dot.dns.yandex.net</button><span class="copy-status" aria-live="polite"></span> | Базовый DNS |
| Yandex DNS Safe | <button type="button" class="copy-host" data-copy="safe.dot.dns.yandex.net" aria-label="Скопировать safe.dot.dns.yandex.net">safe.dot.dns.yandex.net</button><span class="copy-status" aria-live="polite"></span> | Фильтрация по политике сервиса |
| DNS.sb | <button type="button" class="copy-host" data-copy="doh.sb" aria-label="Скопировать doh.sb">doh.sb</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |

## Настройка и проверка

1. Откройте настройки Android и найдите **«Частный DNS»**.
2. Выберите режим с **именем хоста** поставщика.
3. Введите имя выбранного сервера и сохраните настройку.
4. Проверьте, что Android показывает подключение к **частному DNS**.

Важно: список воспроизводит адреса из исходной подборки. Не каждый DoH-адрес из неё автоматически является совместимым DoT-сервером. В частности, ODoH Cloudflare и DNS.sb в исходном перечне указаны как DoH; их нельзя считать подтверждёнными DoT только по совпадению имени хоста. Для GeoHide указан порт 8443, который стандартная настройка Android «Частный DNS» обычно не поддерживает.

Доступность и поддержку DoT для каждого адреса необходимо проверять у оператора. Политики и параметры сервисов могут изменяться.

## Отказ от ответственности

На странице приведена справочная подборка DNS-сервисов сторонних операторов, которые не связаны с владельцем сайта и не контролируются им. Вы выбираете и используете их самостоятельно; владелец сайта не гарантирует доступность, безопасность или условия обработки данных этих сервисов и не несёт ответственности за их работу — в пределах, допускаемых применимым законодательством.

<script>
(() => {
  document.addEventListener("click", async (event) => {
    const button = event.target.closest(".copy-host");
    if (!button) return;
    const status = button.nextElementSibling;
    try {
      await navigator.clipboard.writeText(button.dataset.copy);
      status.textContent = "Скопировано";
    } catch (_) {
      status.textContent = "Не удалось скопировать";
    }
    window.setTimeout(() => { status.textContent = ""; }, 2200);
  });
})();
</script>
