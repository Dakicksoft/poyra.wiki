# Poyra Wiki'ye hoş geldiniz ⚙️

**Poyra**, Türkiye'nin açık kaynak **ödeme mühendisliği** platformudur:
işyerlerini tek API ile banka sanal POS'larına ve ödeme kuruluşlarına bağlar
(orkestrasyon), sonra da işin asıl zor kısmını yapar — **ödeme muhasebesi**:
para gerçekten hesaba geçti mi, banka anlaşılan komisyonu mu kesti,
valör kaç gün gecikti ve bu kaç liraya mal oldu?

> Poyra "tekerlek göbeği" demektir: bütün ödeme yolları dışarıdan gelir,
> tek göbekte birleşir.

## Sayfalar

| Sayfa | İçerik |
|---|---|
| [[Kurulum]] | **Tek komutla geliştirme ortamı (Aspire)**, ilk işyeri + ilk ödeme, üretim (self-host) özeti |
| [[Konnektörler]] | 21 konnektör / üç aile, sertifikasyon durumu, yeni banka ekleme |
| [[Mimari]] | Dört ilke, çözüm yapısı, üç host + tek veritabanı modeli |
| [[SSS]] | Lisans, PCI kapsamı, sertifikasyon, self-host hakkında sık sorulanlar |
| [[Katkı Rehberi]] | Kod kuralları, test beklentisi, commit düzeni |

## Hızlı bağlantılar

- 📚 **[Dokümantasyon sitesi](https://poyra-docs.dakicksoft.com/)** — ürün, akış, muhasebe ve kurulum dokümanlarının tamamı
- 📖 [README](https://github.com/Dakicksoft/poyra#readme) — ürünün tam hikâyesi, ekran görüntüleri ve rakip karşılaştırması
- 🔐 [Güvenlik politikası (SECURITY.md)](https://github.com/Dakicksoft/poyra/blob/main/SECURITY.md) — açık bildirimi tek kanaldan: [Security Advisories](https://github.com/Dakicksoft/poyra/security/advisories/new)
- 🗺️ [Yol haritası](https://github.com/Dakicksoft/poyra#yol-haritas%C4%B1)
- ⚖️ Lisans: [AGPL-3.0](https://github.com/Dakicksoft/poyra/blob/main/LICENSE)

## Poyra'yı üç cümlede tanımak

1. **Orkestrasyon:** akıllı ve *açıklanabilir* yönlendirme (kural DSL'i +
   simülatör + her işlemde "neden bu POS?" gerekçesi), kesintide otomatik
   failover, taksit/vade farkı motoru, kart saklama, abonelik, ödeme linki,
   white-label checkout.
2. **Ödeme muhasebesi:** her tahsilat bankadan alacağa çevrilir; POS ekstresi
   ve banka hesap ekstresiyle (MT940) üç yönlü mutabakat, kuruş toleranssız
   komisyon denetimi, valör kaybının lira cinsinden ölçümü, itiraz takibi.
3. **Türkiye gerçekleri:** taksit + vade farkı (bankacı yuvarlaması),
   TR Karekod, maaş takvimli akıllı yeniden tahsilat (dunning), KVKK ↔ VUK
   dengesi, TR günü (UTC+3) raporlama, Logo/Mikro ERP fişi.
