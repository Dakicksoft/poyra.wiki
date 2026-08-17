# Katkı Rehberi

Katkılar memnuniyetle karşılanır. Kısa yol:

1. Büyük değişiklikten önce bir **issue** açıp yaklaşımı konuşalım — modül
   sınırları ve [[Mimari]] sayfasındaki dört ilke tasarım tartışmasının çerçevesidir.
2. Branch açın, değişikliği yapın; **testsiz davranış değişikliği kabul edilmez**
   (`dotnet test` yeşil olmalı — mimari testler dahil).
3. Commit mesajları Türkçe ve [Conventional Commits](https://www.conventionalcommits.org/)
   düzenindedir: `feat(routing): …` · `fix(panel): …` · `docs: …`
4. PR açıklamasında "neden"i anlatın; arayüz değişikliğinde ekran görüntüsü ekleyin.

## Kod kuralları

- **Dil Türkçe'dir:** arayüz metinleri, kod yorumları, commit mesajları,
  dokümanlar. Yorumlar "ne"yi değil **"neden"**i anlatır.
- **Para daima kuruştur** (`long amountMinor`); kuruş arayüzde asla gizlenmez.
  Bölüşümlerde bankacı yuvarlaması — kuruş kaybolmaz.
- **Zaman:** veritabanında UTC; "gün" hesapları **TR günüdür** (UTC+3).
  Cihaz saati beyandır, yasal zaman sunucudan.
- **Modül sınırı:** modüller birbirine yalnız `*.Contracts` ile bağlanır —
  NetArchTest bekçisi ihlalde testi kırar. `TenantId` taşıyan her varlık
  `ITenantOwned` olmalıdır.
- **Silinmez kayıt:** operasyonel defterlere `DELETE` yazmayın;
  iptal/düzeltme = yeni kayıt.
- Türkçe metin işlerken `ToLowerInvariant` değil `TurkishText` yardımcıları
  ('İ' sorunu — bekçi testi var).

## Test beklentisi

```bash
./scripts/test-hizli.sh    # birim + mimari — Docker gerekmez, saniyeler
./scripts/test-kapsam.sh   # tüm katmanlar + kapsam raporu (Docker gerekir)
```

Kapsam kapısı gerileme kapısıdır: testsiz kod eklenince oran düşer ve PR kırılır.

## Terminoloji sözlüğü

Projede İngilizce sektör terimlerinin yerleşik Türkçe karşılıkları kullanılır:

| İngilizce | Poyra'daki karşılığı |
|---|---|
| tenant | **işyeri** (çok işyerli, çoklu işyeri yapısı) |
| token | **belirteç** |
| dunning | **yeniden tahsilat** |
| failover | **yedeğe geçiş** (ilk geçişte "failover" parantezi) |
| reconciliation | **mutabakat** |
| chargeback / dispute | **harcama itirazı** |

Kod kimlikleri (İngilizce: `Tenant`, `DunningPolicy` vb.) İngilizce kalır;
kural, kullanıcıya görünen metinler ve dokümanlar içindir.
