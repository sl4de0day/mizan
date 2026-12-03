<p align="center">
  <img src="docs/assets/banner.png" alt="Mizan — Türkiye siyasetini resmî, doğrulanabilir kaynaklarla tarafsız karşılaştır" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="Lisans: MIT" src="https://img.shields.io/badge/lisans-MIT-111844?style=flat-square"></a>
  <img alt="Node 22.5+" src="https://img.shields.io/badge/node-22.5%2B-4b5694?style=flat-square&logo=node.js&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.7-4b5694?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Fastify" src="https://img.shields.io/badge/Fastify-5-4b5694?style=flat-square&logo=fastify&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-WAL-4b5694?style=flat-square&logo=sqlite&logoColor=white">
  <img alt="LLM bağımlılığı yok" src="https://img.shields.io/badge/LLM%20ba%C4%9F%C4%B1ml%C4%B1l%C4%B1%C4%9F%C4%B1-yok-7288ae?style=flat-square">
</p>

<p align="center">
  <a href="https://sl4de0day.github.io/mizan/"><b>Tanıtım sayfası</b></a> ·
  <a href="#hızlı-başlangıç"><b>Kurulum</b></a> ·
  <a href="#tarafsızlık-sözleşmesi"><b>Tarafsızlık sözleşmesi</b></a> ·
  <a href="#api"><b>API</b></a>
</p>

---

**Mizan**, TBMM, Anayasa Mahkemesi, Resmî Gazete, TÜİK, YSK ve belediye meclislerinin yayımladığı resmî kayıtları toplar. Bu kayıtları tek bir veritabanında birleştirir ve şu tür sorulara **kaynağı gösterilmiş sayılarla** cevap verir:

> *Bir vekil nasıl oy verdi?* · *Hangi parti hangi konuda kaç teklif verdi?* · *Bir kanun teklifi kimin imzasıyla nereye kadar ilerledi?*

Mizan yorum yapmaz. Ürettiği her cümle, testlerle zorunlu tutulan bir **tarafsızlık sözleşmesine** uyar. Veri yetersiz olduğunda tahmin üretmez, bilerek susar.

<p align="center">
  <img src="docs/assets/ekran-kanun.png" alt="Bir kanunun hikâyesi: imzalar, komisyon ve Genel Kurul" width="88%">
</p>

## Neler yapabilirsiniz

<table>
<tr>
<td width="50%" valign="top">

**Partileri karşılaştırın**<br>
TBMM kayıtlarından, her partinin gündeminin yüzde kaçını hangi konuya ayırdığını görün. Dönemleri birlikte ya da yan yana inceleyin.

</td>
<td width="50%" valign="top">

**Bir kanunun hikâyesini izleyin**<br>
Teklifi kimin verdiğini, kaç imza topladığını ve Genel Kurul'da kimin nasıl oy verdiğini görün. Her halka TBMM kaydına bağlanır.

</td>
</tr>
<tr>
<td valign="top">

**Vekilleri inceleyin**<br>
17–28. dönemlerden 6.156 vekil kaydı. Her vekil için önergeler, konuşmalar, komisyon üyelikleri ve oylama geçmişi.

</td>
<td valign="top">

**Yerel yönetimi takip edin**<br>
73 il belediyesinin meclis kararları ve oylama sonuçları tek bir ekranda.

</td>
</tr>
</table>

<p align="center">
  <img src="docs/assets/ekran-karsilastir.png" alt="Partileri karşılaştır" width="49%">
  <img src="docs/assets/ekran-vekil.png" alt="İl bazında vekillerin oy dağılımı" width="49%">
</p>

## Veri kaynakları

| Kaynak | Toplanan veri |
|---|---|
| **TBMM** | Kanun teklifleri, soru önergeleri, Genel Kurul tutanakları, basılmış oylama cetvelleri |
| **Anayasa Mahkemesi** | Norm denetimi ve siyasi parti kapatma kararları |
| **Resmî Gazete** | Mevzuat ilanları |
| **TÜİK** | Sosyo-ekonomik istatistik bültenleri |
| **YSK** | Seçim sonuçları ve sandalye dağılımları |
| **Belediye meclisleri** | 73 ilin meclis tutanakları ve kararları |

## Nasıl çalışır

```mermaid
flowchart LR
    K["Resmî kaynaklar<br/><sub>TBMM · AYM · Resmî Gazete<br/>TÜİK · YSK · belediyeler</sub>"]
    G["Güvenli toplama<br/><sub>yalnız .gov.tr · SSRF koruması<br/>istek sınırı · devre kesici</sub>"]
    I["İşleme<br/><sub>Türkçe normalleştirme<br/>Naive Bayes konu sınıflandırma<br/>anakronizm koruması</sub>"]
    D[("SQLite · WAL<br/><sub>değişmezlik kuralları</sub>")]
    A["Fastify API<br/><sub>/api/ozet · /api/istatistik<br/>/health (veri tazeliği)</sub>"]
    T["Arayüz<br/><sub>Vite · ESM · SVG grafikler</sub>"]
    K --> G --> I --> D --> A --> T
```

Konu sınıflandırması **çevrimdışı çalışan Multinomial Naive Bayes** modeliyle yapılır. Harici bir LLM'e bağımlılık yoktur. Aynı girdi her zaman aynı sonucu verir. Model yeniden eğitildiğinde, yeni sürüm bir partiyi eskisinden daha fazla kayırıyorsa otomatik olarak reddedilir.

## Tarafsızlık sözleşmesi

Arayüzde görünen her içgörü cümlesi [`tablo/ortak.js`](tablo/ortak.js) içinde üretilir ve [`tablo/test/icgoru.test.js`](tablo/test/icgoru.test.js) tarafından denetlenir. Bir kural bozulursa testler kırılır.

| Kural | Ne garanti eder |
|---|---|
| **T1 · Eşdeğişim** | Verideki iki partinin adı yer değiştirdiğinde, cümlede de birebir yer değiştirir. Hiçbir parti adı koda gömülü değildir. |
| **T2 · Yön iddiası yok** | Dönemler karşılaştırılırken "arttı", "geriledi" gibi fiiller kullanılmaz. Sayılar çıplak hâlde yan yana konur. |
| **T3 · Yasaklı kalıplar** | *çünkü, sayesinde, başarılı, tutarsız, maalesef…* gibi nedensellik ve değer yargısı bildiren kalıplar otomatik olarak reddedilir. |
| **T4 · Suskunluk** | Örneklem güven eşiğinin altındaysa cümle üretilmez ve `null` döner. |
| **Etiket kapısı** | Bakanlık teyitli konu etiketleri eksikse ilgili analiz yayımlanmaz. |
| **Kanıt zinciri** | Resmî kayıtlar arasında sayısal bir uyuşmazlık varsa gizlenmez, açıkça gösterilir. |

## Hızlı başlangıç

Gereksinim: **Node.js 22.5+**

```bash
git clone https://github.com/sl4de0day/mizan.git
cd mizan

# 1) API — http://localhost:8000
cd backend-node
npm install
npm run etl -- backfill --donem 28   # ilk veriyi TBMM'den çeker
npm run dev

# 2) Arayüz — http://localhost:5180 (yeni terminalde)
cd tablo
npm install
npm run dev
```

Geliştirme ortamında `/api` istekleri otomatik olarak `:8000` portuna yönlendirilir. Tüm ETL modları ve ortam değişkenleri [`backend-node/README.md`](backend-node/README.md) dosyasında anlatılıyor.

```bash
cd backend-node && npm test   # backend testleri
cd tablo && npm test          # arayüz ve tarafsızlık testleri
```

## API

| Metot | Uç nokta | Açıklama |
|---|---|---|
| `GET` | `/health` | Sunucu durumu **ve** veri tazeliği (eşik aşılırsa `ok: false`) |
| `GET` | `/api/ozet/yasama` | Dönem bazında teklif, kanunlaşma ve komisyon sayıları |
| `GET` | `/api/ozet/oy` | Parti bazında oylama dağılımları |
| `GET` | `/api/ozet/cesaret` | Söylem ile eylem arasındaki konu tutarlılığı |
| `GET` | `/api/ozet/kanun-hikaye` | Bir kanun teklifinin aşamaları ve kayıt uyuşmazlıkları |
| `GET` | `/api/milletvekili/liste` | Milletvekili sicili ve faaliyet geçmişi |
| `GET` | `/api/yerel-yonetim/kararlar` | Belediye meclisi kararları ve oylama sonuçları |

<details>
<summary><b>Güvenlik</b></summary>

<br>

- **SSRF koruması** ([`kaynakIzin.ts`](backend-node/src/lib/kaynakIzin.ts)) şunları yapar:
  - Yalnızca izinli `.gov.tr` alan adlarına erişim verir.
  - RFC 1918 özel IP bloklarını, bulut metadata adreslerini ve localhost'u reddeder.
  - Yönlendirme zincirindeki her adımı yeniden doğrular.
- **Yönetim uçları** kapalı güvenli çalışır:
  - `ADMIN_TOKEN` tanımlı değilse `/api/admin/*` uçları `503` döner.
  - Token karşılaştırması `crypto.timingSafeEqual` ile yapılır.
- **İstek sınırı ve devre kesici**, resmî sunuculara aşırı yük bindirilmesini önler.
- **Kişisel veri minimizasyonu:** Gereksiz kişisel veri saklanmaz ve demografik tahmin yapılmaz. Bu kural [`kisiselVeri.test.ts`](backend-node/test/kisiselVeri.test.ts) ile denetlenir.

</details>

<details>
<summary><b>Proje yapısı</b></summary>

<br>

```text
mizan/
├── backend-node/            Fastify + TypeScript API
│   ├── src/engines/         kaynak başına toplama motorları (73 belediye dahil)
│   ├── src/lib/             SQLite, HTTP/SSRF, önbellek, Naive Bayes, PDF ayrıştırıcı
│   ├── src/routes/          API uç noktaları
│   ├── src/tools/           ETL, scraper, migrasyon, yedekleme
│   ├── storage/             veritabanı + konu modeli (topic-model.json)
│   └── test/                node:test testleri
├── tablo/                   Vite ile sunulan çok sayfalı arayüz
│   ├── ortak.js             içgörü cümleleri ve tarafsızlık kuralları
│   └── test/                arayüz + tarafsızlık testleri
├── docs/                    tanıtım sayfası (GitHub Pages) ve görseller
└── deputy_master_list.json  17–28. dönem milletvekili ana sicili (6.156 kayıt)
```

</details>

## Yasal uyarı

Mizan, kamuya açık resmî kayıtları kamu yararı amacıyla işler. Proje hiçbir siyasi parti, parlamento grubu, kamu kurumu ya da sivil toplum kuruluşuyla organik, finansal veya kurumsal bağ taşımaz. Kaynak kurumların kayıtlarında tespit edilen hata ve eksikler gizlenmez, kullanıcıya açıkça bildirilir.

## Lisans

[MIT](LICENSE)
