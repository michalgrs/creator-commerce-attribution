# Creator Commerce Attribution

Automatyzacja n8n do przypisywania sprzedaży z kodów twórców, naliczania prowizji oraz obsługi wyjątków w procesie e-commerce.

## Workflow overview

![Workflow Creator Commerce Attribution](01-workflow-overview.png)

## Panel rozliczeń

![Panel Creator Commerce Attribution](02-attribution-panel.png)

## Co robi workflow

Workflow odbiera zdarzenia zamówień przez webhook, waliduje dane i sprawdza kod promocyjny względem konfiguracji twórców. Dla aktywnych kodów twórców przypisuje sprzedaż do odpowiedniej kampanii, nalicza prowizję i zapisuje zdarzenie w rejestrze.

Przypadki wymagające weryfikacji, np. nieznany lub nieaktywny kod, trafiają do osobnego rejestru wyjątków.

## Obsługiwane scenariusze

| Sytuacja | Zachowanie workflow |
| --- | --- |
| Opłacone zamówienie z aktywnym kodem twórcy | Przypisuje sprzedaż do twórcy i kampanii, nalicza prowizję oraz zapisuje zdarzenie. |
| Ten sam event wysłany ponownie | Aktualizuje wpis po `event_id`, bez duplikowania sprzedaży i prowizji. |
| Nieznany kod promocyjny | Zapisuje zdarzenie jako `NEEDS_MAPPING` i tworzy wyjątek do weryfikacji. |
| Kod nieaktywny lub poza okresem obowiązywania | Nie nalicza prowizji i rejestruje wyjątek. |
| Kod ogólny | Zapisuje sprzedaż bez przypisania do twórcy i bez prowizji. |
| Zwrot zamówienia | Zapisuje ujemną korektę prowizji. |
| Niepoprawne dane zdarzenia lub waluta inna niż PLN | Nie nalicza prowizji i tworzy wyjątek. |

## Kluczowe decyzje projektowe

- **Idempotentny zapis zdarzeń** — `event_id` jest kluczem zapisu, więc ponowne dostarczenie tego samego zdarzenia nie tworzy duplikatu.
- **Konfiguracja poza workflow** — kody, okresy aktywności, kampanie i stawki prowizji są utrzymywane w Google Sheets.
- **Oddzielny rejestr wyjątków** — błędne lub niejednoznaczne zdarzenia są widoczne w jednym miejscu, bez blokowania rejestracji danych.
- **Rozliczenia per twórca** — panel pokazuje przychód, prowizje oraz liczbę opłaconych zamówień dla każdego twórcy.

## Struktura danych

- `Kody twórców` — konfiguracja kodów, twórców, kampanii i stawek prowizji.
- `Rejestr zdarzeń` — historia przypisanych oraz nieprzypisanych zdarzeń.
- `Wyjątki` — zdarzenia wymagające ręcznej weryfikacji.
- `Rozliczenie twórców` — bieżące rozliczenie sprzedaży i prowizji per twórca.
- `Panel` — widok operacyjny procesu.

## Uruchomienie

1. Zaimportuj plik `Creator Commerce Attribution.sanitized.json` do n8n.
2. Skonfiguruj własne poświadczenia Google Sheets.
3. Wskaż własny arkusz w node’ach Google Sheets.
4. Wyślij testowe zdarzenie HTTP `POST` na webhook workflow.

Przykładowy payload:

```json
{
  "event_id": "EVT-PAID-1001",
  "event_type": "ORDER_PAID",
  "order_id": "ORD-1001",
  "order_date_utc": "2026-08-24T12:00:00Z",
  "promo_code": "FITDEMO10",
  "commission_base_pln": 500,
  "currency": "PLN"
}
```

## Zakres demonstracyjny i wdrożenie produkcyjne

Projekt korzysta z demonstracyjnego webhooka i Google Sheets. Przy integracji produkcyjnej, np. z Shopify, należy skonfigurować mapowanie zdarzeń sklepowych, weryfikację podpisu webhooka, obsługę ponowień i kolejności zdarzeń oraz dobrać trwałe miejsce przechowywania danych do skali procesu.

> Eksport workflow jest zanonimizowany i nie zawiera poświadczeń ani identyfikatorów używanego arkusza.
