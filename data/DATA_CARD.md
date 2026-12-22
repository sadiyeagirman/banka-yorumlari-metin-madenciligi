# Veri Kartı – Türk Bankalarının Mobil Uygulama Yorumları

**Kaynak:** Google Play Store, herkese açık kullanıcı yorumları (dil: Türkçe, ülke: Türkiye)
**Toplama yöntemi:** `google-play-scraper` Python kütüphanesi (resmî API değildir), en yeni yorumlardan geriye doğru, banka başına en fazla 3000 yorum
**Toplama tarihi:** 2026-12-19
**Kayıt sayısı (temizlik sonrası):** 15000

| Banka | Uygulama kimliği | Yorum | Tarih aralığı | Ortalama yıldız (örneklem) |
|---|---|---|---|---|
| Akbank | `com.akbank.android.apps.akbank_direkt` | 3000 | 2026-02-08 – 2026-12-18 | 3.14 |
| Garanti BBVA | `com.garanti.cepsubesi` | 3000 | 2026-08-14 – 2026-12-18 | 3.46 |
| Yapı Kredi | `com.ykb.android` | 3000 | 2026-10-05 – 2026-12-18 | 4.21 |
| Ziraat Bankası | `com.ziraat.ziraatmobil` | 3000 | 2026-04-02 – 2026-12-18 | 3.44 |
| İş Bankası | `com.pozitron.iscep` | 3000 | 2026-08-24 – 2026-12-18 | 3.28 |

## Alanlar
| Sütun | Açıklama |
|---|---|
| kayit_id | Yorum kimliğinin SHA-256 özetinin ilk 16 karakteri (geri çözülemez) |
| banka | Uygulamanın ait olduğu banka |
| metin | Yorum metni |
| puan | 1–5 yıldız |
| tarih | Yorumun yazıldığı zaman |
| begeni | Yorumu "faydalı" bulan kişi sayısı |
| surum | Yorum yazılırken kullanılan uygulama sürümü (boş olabilir) |
| banka_yaniti_var | Bankanın yoruma cevap verip vermediği |

## Bilinen sınırlılıklar
- Google Play tüm yorumları göstermeyebilir; örneklem en yeni yorumlardır, tüm kullanıcıları temsil etmez.
- Yorum yazanlar memnuniyetsiz kullanıcılara doğru eğilimli olabilir (seçilim yanlılığı).
- Banka başına aynı sayıda yorum alındığı için bankaların tarih aralıkları farklıdır.
- Yıldız puanı, yorum metniyle her zaman uyuşmaz (zayıf etiket).

## Etik notlar
Kullanıcı adı, profil fotoğrafı ve banka cevap metni toplanmamıştır. Ham veri kişisel bilgi içermez. Yorumlar yalnızca toplu analiz için kullanılır; örnek alıntılarda kişiyi tanıtabilecek ayrıntılar çıkarılır. Bu çalışma hiçbir bankayla ilişkili değildir.
