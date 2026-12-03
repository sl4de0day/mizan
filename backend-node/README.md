# Mizan · Backend

Resmî kamu kaynaklarından veriyi toplayan, işleyen ve [`tablo/`](../tablo) arayüzüne sunan Fastify + TypeScript API'si.

## Hızlı başlangıç

```bash
npm install
cp .env.example .env     # isteğe bağlı
npm run dev              # http://localhost:8000
```

Veritabanı (`storage/analytics.db`) ilk açılışta boş oluşturulur. Doldurmak için:

```bash
npm run etl -- backfill --donem 28   # TBMM 28. dönem: kanun, önerge, tutanak
npm run etl -- incremental           # gecelik artımlı güncelleme
```

Diğer ETL modları: `aym`, `aym-parti`, `gazete`, `tuik`, `ysk`, `ysk-tarihsel`, `oylama`, `oy`, `parti-program`, `yerel-yonetim`, `train-topic`.

## Dizinler

| Dizin | İçerik |
|---|---|
| `src/engines/` | Kaynak başına veri toplama motorları (TBMM, AYM, Resmî Gazete, TÜİK, YSK, 81 il belediyesi) |
| `src/lib/` | SQLite, HTTP + SSRF koruması, önbellek, Naive Bayes, oylama PDF ayrıştırıcı |
| `src/routes/` | Fastify uç noktaları |
| `src/tools/` | ETL, scraper, migrasyon ve yedekleme komutları |
| `test/` | `node:test` ile birim ve sözleşme testleri |

## Ortam değişkenleri

| Değişken | Varsayılan | Açıklama |
|---|---|---|
| `PORT` | `8000` | API portu |
| `ADMIN_TOKEN` | — | Tanımlı değilse `/api/admin/*` 503 döner |
| `GEMINI_API_KEY` | — | Haber özetleme (isteğe bağlı) |
| `STORAGE_DIR` | `storage` | Veritabanı ve model dizini |
| `ETL_DISABLED` / `GUNDEM_DISABLED` / `BACKUP_DISABLED` | — | `1` verilirse ilgili zamanlanmış iş kapanır |

## Komutlar

```bash
npm test          # tüm testler
npm run build     # tsc --noEmit tip kontrolü
npm run backup    # veritabanı yedeği
```
