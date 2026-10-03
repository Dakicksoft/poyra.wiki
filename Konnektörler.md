# Konnektörler

Poyra bankalarla **protokol** üzerinden konuşur: NestPay bir bankanın değil,
onlarca bankanın kullandığı altyapının adıdır. Aynı desen ödeme kuruluşlarında
da geçerlidir — CCPayment tek konnektördür ama arkasında yedi marka vardır.

**21 konnektör, üç aile:**

## Banka sanal POS'ları

| Anahtar | Banka / kapsam |
|---|---|
| `nestpay` | NestPay/EST — İş, Ziraat, Halk, TEB, ING, Şeker, Akbank, Anadolu, Alternatif, Türkiye Finans, QNB, Cardplus |
| `gvp` | Garanti BBVA (3D_PAY) |
| `payflex` | VakıfBank (Ortak Ödeme Sayfası) |
| `posnet` | Yapı Kredi (OOS) |
| `intervpos` | Denizbank InterVPOS (3D Pay) |
| `kuveytturk` | Kuveyt Türk (BOA/PayGate) |
| `vakifkatilim` | Vakıf Katılım (BOA/PayGate) |
| `payfor` | QNB Finansbank PayFor (3DPay) |

## Ödeme kuruluşları (yurt içi)

| Anahtar | Sağlayıcı / kapsam |
|---|---|
| `iyzico` | İyzico (IYZWSv2) |
| `craftgate` | Craftgate — ortak sayfa **ve** 3DS'li direct |
| `paynkolay` | PayNKolay |
| `payten` | Payten/MSU — Paratika, VakıfPayS, ZiraatPay |
| `ccpayment` | Sipay, QNBPay, Vepara, PayBull, Parolapara, IQmoney, HalkÖde |
| `moka` | Moka |
| `tami` | Tami |
| `parampos` | ParamPos (TurkPos) — SOAP/XML |
| `ahlpay` | AHL Pay |
| `paytr` | PayTR |
| `lidio` | Lidio |

## E-ihracat ve test

| Anahtar | Sağlayıcı / kapsam |
|---|---|
| `stripe` | Stripe Checkout — yurt dışı satış |
| `adyen` | Adyen Pay by Link — yurt dışı satış |
| `mockbank` | Test bankası (sihirli tutarlar) |

Hosted / 3DS'li direct ayrımı, taksit-iptal-iade yetenek matrisi ve bilinçli
boşlukların gerekçeleri için [README'deki Konnektörler bölümüne](https://github.com/Dakicksoft/poyra#konnektörler) bakın.

## Sertifikasyon durumu

⚠️ Şu konnektörler **sertifikasyon bekliyor**: `intervpos` · `kuveytturk` ·
`vakifkatilim` · `payfor` · `iyzico` · `moka` · `payten` · `ccpayment` ·
`paynkolay` · `tami` · `ahlpay` · `parampos` · `paytr` · `craftgate`.

Bu adaptörlerin akışı, tutar biçimi, hash yapısı ve hata eşlemesi kurulu ve
testlidir; ama alan adları, imza sırası ve durum kodları sağlayıcının kendi
dokümanıyla doğrulanmadan **üretim trafiği açılmamalıdır**. Koddaki karşılıkları
`TODO(cert)` işaretleridir:

```bash
grep -rn "TODO(cert)" src/Connectors
```

`gvp`, `payflex`, `posnet` ve `nestpay` de sandbox doğrulaması bekleyen maddeler
taşır; `stripe`/`adyen` sertifikasyon gerektirmez.

## Çalışma zamanında keşif

- Katalog: `GET /v1/connectors/catalog` — kimlik alanı şemaları dahil
  (paneldeki POS ekleme formu bu şemadan üretilir)
- "Benim kurulumum bugün ne yapabilir": `GET /v1/platform/capabilities`

## Yeni banka konnektörü eklemek

1. `src/Connectors/Poyra.Connectors.<Banka>/` projesi açın; `IPaymentConnector`'ı
   uygulayın — bankanın desteklediği kadarını **beyan edin**, yetenek matrisi
   rota kararında zorlanır.
2. Kataloğa ekleyin ve `ConnectorRegistry` anahtar listesine girin — DI kaydı
   tek başına yetmez.
3. Hash/imza mantığını birim testle kanıtlayın; ortak sözleşme için ayrıca test
   gerekmez — **konnektör uyum kiti** listeyi DI kaydından okur ve yeni
   konnektörü kendiliğinden kapsar.
4. Mümkünse `ProbeAsync` uygulayın — canary sağlık yoklaması ve panel
   "Test et" butonu bundan beslenir.
5. Bankanın gün sonu ekstre formatı varsa `IStatementParser` ile ekleyin.
6. Banka dokümanı olmadan yazılan adaptörler katalogda **"SERTİFİKASYON
   BEKLİYOR"** işaretlenir.
