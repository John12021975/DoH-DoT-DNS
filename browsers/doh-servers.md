# Браузеры — DNS-over-HTTPS

Полные адреса ниже предназначены для браузеров и приложений, которые позволяют вручную задать DNS-over-HTTPS (DoH).

Нажмите на синюю кнопку с адресом нужного сервера — полный DoH URL скопируется в буфер обмена, а рядом появится надпись «Скопировано». Затем откройте настройки браузера, выберите пользовательского поставщика защищённого DNS и вставьте скопированный адрес.

Для браузера нужен **полный URL**, начинающийся с `https://` и обычно заканчивающийся на `/dns-query`. Не удаляйте протокол, путь или порт, если он указан.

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

| Сервис | DoH URL | Назначение |
|---|---|---|
| malw.link | <button type="button" class="copy-host" data-copy="https://dns.malw.link/dns-query" aria-label="Скопировать https://dns.malw.link/dns-query">https://dns.malw.link/dns-query</button><span class="copy-status" aria-live="polite"></span> | DNS с фильтрацией нежелательных доменов |
| Cloudflare Gateway | <button type="button" class="copy-host" data-copy="https://5u35p8m9i7.cloudflare-gateway.com/dns-query" aria-label="Скопировать https://5u35p8m9i7.cloudflare-gateway.com/dns-query">https://5u35p8m9i7.cloudflare-gateway.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Персональный DNS-адрес Gateway |
| Xbox-DNS | <button type="button" class="copy-host" data-copy="https://xbox-dns.ru/dns-query" aria-label="Скопировать https://xbox-dns.ru/dns-query">https://xbox-dns.ru/dns-query</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| GeoHide DNS | <button type="button" class="copy-host" data-copy="https://dns.geohide.ru:8443/dns-query" aria-label="Скопировать https://dns.geohide.ru:8443/dns-query">https://dns.geohide.ru:8443/dns-query</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| Comss.one | <button type="button" class="copy-host" data-copy="https://dns.comss.one/dns-query" aria-label="Скопировать https://dns.comss.one/dns-query">https://dns.comss.one/dns-query</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| NullsProxy DNS | <button type="button" class="copy-host" data-copy="https://dns.nullsproxy.com/dns-query" aria-label="Скопировать https://dns.nullsproxy.com/dns-query">https://dns.nullsproxy.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| AstraCat | <button type="button" class="copy-host" data-copy="https://dns.astracat.ru/dns-query" aria-label="Скопировать https://dns.astracat.ru/dns-query">https://dns.astracat.ru/dns-query</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |

## Резолверы с акцентом на конфиденциальность

| Сервис | DoH URL | Назначение |
|---|---|---|
| Digitale-Gesellschaft | <button type="button" class="copy-host" data-copy="https://dns.digitale-gesellschaft.ch/dns-query" aria-label="Скопировать https://dns.digitale-gesellschaft.ch/dns-query">https://dns.digitale-gesellschaft.ch/dns-query</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| Digitale-Gesellschaft 2 | <button type="button" class="copy-host" data-copy="https://dns2.digitale-gesellschaft.ch/dns-query" aria-label="Скопировать https://dns2.digitale-gesellschaft.ch/dns-query">https://dns2.digitale-gesellschaft.ch/dns-query</button><span class="copy-status" aria-live="polite"></span> | Альтернативный DNS |
| LibreDNS | <button type="button" class="copy-host" data-copy="https://doh.libredns.gr/dns-query" aria-label="Скопировать https://doh.libredns.gr/dns-query">https://doh.libredns.gr/dns-query</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |
| UncensoredDNS Anycast | <button type="button" class="copy-host" data-copy="https://anycast.uncensoreddns.org/dns-query" aria-label="Скопировать https://anycast.uncensoreddns.org/dns-query">https://anycast.uncensoreddns.org/dns-query</button><span class="copy-status" aria-live="polite"></span> | Anycast-адрес DNS |
| UncensoredDNS Unicast | <button type="button" class="copy-host" data-copy="https://unicast.uncensoreddns.org/dns-query" aria-label="Скопировать https://unicast.uncensoreddns.org/dns-query">https://unicast.uncensoreddns.org/dns-query</button><span class="copy-status" aria-live="polite"></span> | Unicast-адрес DNS |
| SWITCH | <button type="button" class="copy-host" data-copy="https://dns.switch.ch/dns-query" aria-label="Скопировать https://dns.switch.ch/dns-query">https://dns.switch.ch/dns-query</button><span class="copy-status" aria-live="polite"></span> | Академический DNS |
| Quad9 | <button type="button" class="copy-host" data-copy="https://dns.quad9.net/dns-query" aria-label="Скопировать https://dns.quad9.net/dns-query">https://dns.quad9.net/dns-query</button><span class="copy-status" aria-live="polite"></span> | Защита от известных вредоносных доменов |
| RethinkDNS | <button type="button" class="copy-host" data-copy="https://basic.rethinkdns.com/dns-query" aria-label="Скопировать https://basic.rethinkdns.com/dns-query">https://basic.rethinkdns.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Фильтрация по настройкам сервиса |
| Control D Unfiltered | <button type="button" class="copy-host" data-copy="https://freedns.controld.com/p0/dns-query" aria-label="Скопировать https://freedns.controld.com/p0/dns-query">https://freedns.controld.com/p0/dns-query</button><span class="copy-status" aria-live="polite"></span> | Без фильтрации |
| Control D Malware | <button type="button" class="copy-host" data-copy="https://freedns.controld.com/p2/dns-query" aria-label="Скопировать https://freedns.controld.com/p2/dns-query">https://freedns.controld.com/p2/dns-query</button><span class="copy-status" aria-live="polite"></span> | Фильтрация вредоносных доменов |

## Публичные и универсальные резолверы

| Сервис | DoH URL | Назначение |
|---|---|---|
| Google Public DNS | <button type="button" class="copy-host" data-copy="https://dns.google/dns-query" aria-label="Скопировать https://dns.google/dns-query">https://dns.google/dns-query</button><span class="copy-status" aria-live="polite"></span> | Универсальный публичный DNS |
| OpenDNS | <button type="button" class="copy-host" data-copy="https://doh.opendns.com/dns-query" aria-label="Скопировать https://doh.opendns.com/dns-query">https://doh.opendns.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS Cisco OpenDNS |
| NextDNS | <button type="button" class="copy-host" data-copy="https://dns.nextdns.io/dns-query" aria-label="Скопировать https://dns.nextdns.io/dns-query">https://dns.nextdns.io/dns-query</button><span class="copy-status" aria-live="polite"></span> | Настраиваемый DNS |
| Cloudflare | <button type="button" class="copy-host" data-copy="https://1dot1dot1dot1.cloudflare-dns.com/dns-query" aria-label="Скопировать https://1dot1dot1dot1.cloudflare-dns.com/dns-query">https://1dot1dot1dot1.cloudflare-dns.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Универсальный публичный DNS |
| Cloudflare Classic | <button type="button" class="copy-host" data-copy="https://cloudflare-dns.com/dns-query" aria-label="Скопировать https://cloudflare-dns.com/dns-query">https://cloudflare-dns.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Универсальный публичный DNS |
| Cloudflare ODoH | <button type="button" class="copy-host" data-copy="https://odoh.cloudflare-dns.com/dns-query" aria-label="Скопировать https://odoh.cloudflare-dns.com/dns-query">https://odoh.cloudflare-dns.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Oblivious DNS-over-HTTPS |
| Cloudflare Malware Filter | <button type="button" class="copy-host" data-copy="https://security.cloudflare-dns.com/dns-query" aria-label="Скопировать https://security.cloudflare-dns.com/dns-query">https://security.cloudflare-dns.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Фильтрация вредоносных доменов |
| AdGuard DNS | <button type="button" class="copy-host" data-copy="https://dns.adguard-dns.com/dns-query" aria-label="Скопировать https://dns.adguard-dns.com/dns-query">https://dns.adguard-dns.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Фильтрация рекламы и трекеров |
| AdGuard DNS Unfiltered | <button type="button" class="copy-host" data-copy="https://unfiltered.adguard-dns.com/dns-query" aria-label="Скопировать https://unfiltered.adguard-dns.com/dns-query">https://unfiltered.adguard-dns.com/dns-query</button><span class="copy-status" aria-live="polite"></span> | Без фильтрации |
| Yandex DNS Basic | <button type="button" class="copy-host" data-copy="https://common.dot.dns.yandex.net/dns-query" aria-label="Скопировать https://common.dot.dns.yandex.net/dns-query">https://common.dot.dns.yandex.net/dns-query</button><span class="copy-status" aria-live="polite"></span> | Базовый DNS |
| Yandex DNS Safe | <button type="button" class="copy-host" data-copy="https://safe.dot.dns.yandex.net/dns-query" aria-label="Скопировать https://safe.dot.dns.yandex.net/dns-query">https://safe.dot.dns.yandex.net/dns-query</button><span class="copy-status" aria-live="polite"></span> | Фильтрация по политике сервиса |
| DNS.sb | <button type="button" class="copy-host" data-copy="https://doh.sb/dns-query" aria-label="Скопировать https://doh.sb/dns-query">https://doh.sb/dns-query</button><span class="copy-status" aria-live="polite"></span> | Публичный DNS |

## Настройка в браузере

1. Откройте настройки браузера.
2. Найдите раздел **Безопасность**, **Конфиденциальность** или **Защищённый DNS / DNS-over-HTTPS**.
3. Включите защищённый DNS.
4. Выберите **Пользовательский поставщик / Custom provider**.
5. Нажмите на синюю кнопку нужного сервера выше, чтобы скопировать полный адрес.
6. Вставьте адрес в поле поставщика DNS и сохраните настройку.

**Где найти настройку:**

- **Google Chrome:** Настройки → Конфиденциальность и безопасность → Безопасность → Использовать безопасный DNS → Пользовательский поставщик.
- **Microsoft Edge:** Настройки → Конфиденциальность, поиск и службы → Безопасность → Использовать безопасный DNS → Выбрать поставщика службы → Ввести пользовательского поставщика.
- **Mozilla Firefox:** Настройки → Приватность и защита → DNS через HTTPS. Откройте расширенные настройки защиты и выберите пользовательского поставщика.
- **Brave:** Настройки → Безопасность и конфиденциальность → Безопасность → Использовать безопасный DNS → Пользовательский поставщик.

Названия и расположение пунктов могут отличаться в зависимости от версии браузера. Если браузер не предлагает поле для пользовательского DoH URL, напрямую добавить адрес в нём нельзя.

**Важно:** Safari не предоставляет отдельного поля для ввода пользовательского DoH-адреса в настройках самого браузера. На устройствах Apple защищённый DNS настраивается на уровне системы, например с помощью DNS-профиля.

## Примечание

Список включает адреса из исходной подборки. Наличие адреса в списке не подтверждает текущую доступность, скорость, отсутствие журналирования или фактическую политику фильтрации. Проверяйте параметры и политику оператора по его официальной документации.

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
