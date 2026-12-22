# Dijital Bankacılıkta 1 Yıldızın Anatomisi

**Türk bankalarının mobil uygulamalarına yazılan 15.000 Google Play yorumu üzerinde duygu analizi ve konu etiketleme**

![Python](https://img.shields.io/badge/Python-3-blue) ![Kaggle](https://img.shields.io/badge/Kaggle-Notebooks-20BEFF) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-BERTurk-yellow) ![scikit-learn](https://img.shields.io/badge/scikit--learn-NMF%20%7C%20LogReg-orange)

> **İş sorusu:** Bankaların mobil uygulamalarında 1–2 yıldızlı yorumları en çok hangi konular tetikliyor ve bankalar bu konularda nasıl ayrışıyor?

---

## Özet (TL;DR)

- **En büyük şikâyet "güncelleme sonrası açılmama ve çökme".** 1–2 yıldızlı şikâyetlerin **%24**'ü bu konuda. Teknik erişim sorunları (giriş, hata, NFC, güncelleme) birlikte şikâyetlerin **%43,8**'ini oluşturuyor.
- **Bankalar farklı yerlerden yara alıyor.** Garanti BBVA'da en büyük şikâyet **EFT/havale ücreti** (şikâyetlerinin %20,9'u). İş Bankası (%33,0), Ziraat (%30,2) ve Yapı Kredi (%25,4) ise en çok **güncelleme sonrası çökme** şikâyeti alıyor.
- **En iyi duygu modeli BERTurk.** İnce ayarlı BERTurk testte **macro-F1 0,900** aldı. Klasik TF-IDF + Lojistik Regresyon 0,878 ile çok yakın kalırken yaklaşık 20 kat daha hızlı tahmin yapıyor.

![Öncelik matrisi](figures/oncelik_matrisi.png)

*Öncelik matrisi: her nokta bir şikâyet konusu. Yatay eksen konunun kaç yorumda geçtiğini, dikey eksen o konudaki yorumların ne kadarının 1–2 yıldız olduğunu gösterir. Hata çubukları %95 Wilson güven aralığıdır.*

---

## 1. Problem

Bir bankanın mobil uygulamasına her gün yüzlerce yorum yazılır. Müşteri deneyimi ekipleri bunları elle okuyamaz ama şu soruların cevabını bilmek ister: *Kullanıcıları en çok ne kızdırıyor? Önce hangi sorunu çözmeliyiz? Rakiplerden hangi konuda geride kalıyoruz?* Bu proje, yorumları otomatik olarak **duygu** (olumlu/olumsuz) ve **konu** (neden şikâyet ediliyor) açısından analiz edip bu soruları cevaplar.

## 2. Veri

| | |
|---|---|
| Kaynak | Google Play Store, herkese açık Türkçe yorumlar (`google-play-scraper`) |
| Bankalar | Akbank, Garanti BBVA, İş Bankası (İşCep), Yapı Kredi, Ziraat Bankası |
| Büyüklük | Banka başına en yeni 3.000 yorum, toplam 15.000 |
| Tarih aralığı | 2026-02-08 – 2026-12-18 (banka başına farklı, bkz. veri kartı) |
| Toplama tarihi | 2026-12-19 |
| Kişisel veri | Kullanıcı adı ve profil bilgisi **toplanmadı**; yorum kimlikleri SHA-256 ile özetlendi |

Ayrıntılar: [data/DATA_CARD.md](data/DATA_CARD.md)

**Veri hunisi:** 15.000 ham yorum → 14.999 (1 İngilizce yorum çıkarıldı, kopya yok) → **14.468** duygu analizine uygun (3 yıldızlılar hariç) → 8.733 konu modellemeye uygun (en az 3 anlamlı kelime) → **4.518** konu keşfinde kullanılan 1–2 yıldızlı şikâyet.

![Veri hunisi](figures/veri_hunisi.png)

## 3. Yöntem

```mermaid
flowchart LR
    A[Google Play<br/>15.000 yorum] --> B[Türkçe temizlik<br/>I/ı, İ/i, emoji, tekrar harf]
    B --> C[Zayıf etiket<br/>1-2 yıldız olumsuz, 4-5 olumlu]
    C --> D[Duygu analizi<br/>5 yöntem karşılaştırması]
    B --> E[Konu keşfi<br/>NMF, LDA, BERTopic]
    E --> F[Konu etiketleme<br/>insan-okur adlar]
    D --> G[Birleşik içgörü<br/>öncelik matrisi, banka × konu]
    F --> G
```

| Notebook | Ne yapar |
|---|---|
| [01_veri_toplama](notebooks/01_veri_toplama.ipynb) | Uygulama kimliklerini doğrular, yorumları sayfalayarak toplar, kimlikleri özetler, veri kartını üretir |
| [02_on_isleme_eda](notebooks/02_on_isleme_eda.ipynb) | Keşifsel analiz, Türkçeye özgü temizlik, dil tespiti, zayıf etiketler, log-odds ile ayırt edici kelimeler |
| [03_duygu_analizi](notebooks/03_duygu_analizi.ipynb) | 5 yöntemi aynı test kümesinde karşılaştırır, hata analizi ve açıklanabilirlik |
| [04_konu_etiketleme_icgoru](notebooks/04_konu_etiketleme_icgoru.ipynb) | Konu keşfi ve etiketleme, doğrulama, öncelik matrisi, banka ve zaman kırılımı |

### Duygu analizi
Etiketler yıldızlardan üretildi (zayıf etiket). Veri %70 eğitim / %15 doğrulama / %15 test olarak sınıf oranları korunarak bölündü (SEED = 42). Model seçimi yalnızca doğrulama kümesinde yapıldı. Ana metrik **macro-F1**: olumsuz yorumlar azınlıkta (%36) olduğu için accuracy tek başına yanıltıcı olur.

### Konu etiketleme
Konular yalnızca 1–2 yıldızlı yorumlarda keşfedildi: tüm yorumlarla denendiğinde olumlu yorumlar içeriksiz kümelere ("güzel", "teşekkürler") bölünüp şikâyetleri bastırıyordu. Ana model TF-IDF + **NMF** (12 konu). LDA taban çizgisi ve BERTopic (çok dilli MiniLM embedding'leri) ile karşılaştırıldı. Makine çıktıları ("giriş_yapamıyorum_gündür") insan-okur adlara ("Uygulamaya giriş yapamama") çevrildi. Etiketler konu numarasına değil anahtar kelimelere bağlı olduğu için kütüphane sürümü değişse de doğru konuya gider. Sonra model tüm yorumlara uygulanıp yıldızlarla birleştirildi.

## 4. Sonuçlar

### Duygu analizi: aynı test kümesinde 5 yöntem (2.171 yorum)

| Yöntem | Doğrulama macro-F1 | Test accuracy | **Test macro-F1** | Olumsuz recall | ROC-AUC | 1.000 yorum tahmin süresi |
|---|---|---|---|---|---|---|
| Dummy (taban çizgisi) | 0,389 | 0,636 | 0,389 | 0,000 | – | 0,001 sn |
| Sözlük + olumsuzluk kuralı | 0,803 | 0,840 | 0,820 | 0,694 | – | 0,011 sn |
| TF-IDF + Lojistik Regresyon | 0,892 | 0,885 | 0,878 | 0,877 | 0,943 | 0,146 sn |
| TF-IDF + LinearSVC | 0,889 | 0,884 | 0,877 | 0,872 | 0,943 | 0,148 sn |
| **BERTurk ince ayarı** | **0,918** | **0,905** | **0,900** | 0,936 | **0,952** | 3,05 sn |
| Hazır Türkçe duygu modeli (eğitimsiz) | 0,839 | 0,834 | 0,830 | 0,947 | 0,919 | 5,72 sn |

![Model karşılaştırması](figures/model_karsilastirma.png)

- Her yoruma "olumlu" diyen Dummy model **%63,6 accuracy** alıyor ama tek bir olumsuz yorumu bile yakalayamıyor. Bu, accuracy'nin neden ana metrik olmadığını gösteriyor.
- Kendi verimizle eğitilen BERTurk, başka alanlarda eğitilmiş hazır modeli 7 puan geçiyor (0,900'e karşı 0,830): alan uyarlaması fark yaratıyor.
- Uzun yorumlarda (11+ kelime) klasik model zorlanıyor (macro-F1 0,787; kısa yorumlarda 0,843).

![Lojistik regresyon katsayıları](figures/logreg_katsayilar.png)

### Konu etiketleme: 12 NMF konusu, 10 insan-okur etiket

Üç konu ("beş para etmez", "gördüğüm en kötü", "berbat") somut bir sorun belirtmediği için tek etiket altında toplandı.

| Konu | Grup | Yorum sayısı* | Olumsuz oranı (%95 GA) |
|---|---|---|---|
| Güncelleme sonrası açılmama ve çökme | Erişim ve teknik | 1.651 | %59 (57–62) |
| Genel memnuniyetsizlik / kullanışsız arayüz | Genel tepki | 891 | %58 (55–62) |
| Müşteri hizmetlerine ulaşamama | Müşteri hizmetleri | 835 | %55 (52–59) |
| Kredi kartı, limit ve hesap işlemleri | Kredi ve kart | 709 | %62 (58–65) |
| NFC kimlik doğrulama | Erişim ve teknik | 655 | %68 (64–71) |
| EFT/havale ücreti (maaş müşterisi) | Ücretler | 510 | %64 (60–68) |
| İşlem ücreti ve işlem sırasında donma | Ücretler | 455 | %57 (53–62) |
| Para transferi ve ATM kesintileri | Ücretler | 380 | %65 (60–69) |
| Sürekli hata mesajları | Erişim ve teknik | 268 | %80 (75–85) |
| Uygulamaya giriş yapamama | Erişim ve teknik | 251 | %69 (63–75) |

\* Konu modeli en az 3 anlamlı kelimesi olan bütün yorumlara (her yıldız seviyesinden) uygulandı. Hiçbir konuya yeterince ait olmayan 2.128 yorum (çoğunlukla genel övgü) "konu dışı" sayıldı. Bu grubun olumsuz oranı yalnızca %21.

![Banka × konu ısı haritası](figures/banka_konu_isi_haritasi.png)

**Sağlamlık kontrolleri**
- **Konu sayısı taraması:** K = 6–16 arasında NMF ve LDA için NPMI coherence ve çeşitlilik hesaplandı. K = 12, en yüksek coherence'ı veren değer değil (NMF'de en yüksek K = 10, NPMI 0,100). Seçimi konuların yorumlanabilirliğine göre yaptım: K = 12'de NFC, EFT ücreti ve müşteri hizmetleri ayrı konular olarak ayrışıyor. NMF'nin çeşitliliği (0,90) LDA'dan (0,85) yüksek.
- **BERTopic karşılaştırması:** BERTopic 11 konu buldu. NMF konularıyla örtüşmesi düşük (NMI = 0,165). Yani konu sınırları kullanılan yönteme duyarlı. Bulgular "kesin kategoriler" olarak değil, "şikâyetlerin ana temaları" olarak okunmalı.

## 5. İş önerileri

1. **Sürüm kalitesine yatırım.** Güncelleme sonrası çökme hem en hacimli şikâyet konusu hem de üç bankanın bir numaralı sorunu. Kademeli dağıtım (staged rollout) ve cihaz uyumluluk testleri, en geniş kullanıcı kitlesini etkileyen sorunu azaltabilir.
2. **NFC kimlik doğrulamaya yardımcı akış.** Öncelik matrisinin sağ üst çeyreğindeki tek konu bu: çok konuşuluyor ve çok olumsuz (%68). NFC okumayan cihazlar için alternatif doğrulama yolu ve adım adım rehber eklenebilir.
3. **Garanti BBVA için ücret iletişimi.** Bu bankada şikâyetlerin beşte biri, maaş müşterilerinden alınan EFT/havale ücretiyle ilgili. Ücret politikası ya da en azından bunun nasıl anlatıldığı gözden geçirilebilir.
4. **"Sürekli hata" mesajları.** Yorumların %80'i olumsuz. Hacmi düşük ama en sert tepki bu konuda. Hata mesajlarının anlaşılır hale getirilmesi hızlı bir kazanım olabilir.

## 6. Sınırlılıklar

- **Zayıf etiketler:** Duygu etiketleri yıldızdan üretildi. 5 yıldız verip şikâyet eden kullanıcılar etiket gürültüsü yaratır. Test kümesinden 200 yorum (`manuel_kontrol.csv`) elle kontrol için ayrıldı, henüz etiketlenmedi.
- **Farklı tarih aralıkları:** Her bankadan en yeni 3.000 yorum alındığı için Akbank'ın verisi 10 ayı, Yapı Kredi'ninki 2,5 ayı kapsıyor. Bankalar arası karşılaştırma bu farkı içerir.
- **Seçilim yanlılığı:** Yorum yazanlar tüm kullanıcıları temsil etmez. Yalnızca Android (Google Play) kullanıcıları var.
- **Konu doğrulaması:** Konu etiketleri temsilî yorumlarla kontrol edildi. 150 yorumluk elle doğrulama seti (`dogrulama_seti.csv`) ve kelime izinsiz giriş testi hazır ama henüz doldurulmadı.
- **Nedensellik yok:** Bulgular, hangi konunun olumsuz yorumlarla *birlikte* görüldüğünü gösterir. Bir konunun puanı *düşürdüğünü* kanıtlamaz.

## 7. Nasıl çalıştırılır

Notebook'lar Kaggle'da zincir halinde çalışır. Her biri bir öncekinin çıktısını *Add Input → Your Work → Notebooks* ile girdi olarak alır.

| Notebook | Kaggle | Girdi | Ayar |
|---|---|---|---|
| 01 Veri toplama | [kaggle.com/sadiyeagirman/code](https://www.kaggle.com/sadiyeagirman/code) | – | Internet On |
| 02 Ön işleme ve EDA | [banka-yorumlar-02-n-leme-ve-eda](https://www.kaggle.com/code/sadiyeagirman/banka-yorumlar-02-n-leme-ve-eda) | 01 | Internet On |
| 03 Duygu analizi | [banka-yorumlar-03-duygu-analizi](https://www.kaggle.com/code/sadiyeagirman/banka-yorumlar-03-duygu-analizi) | 02 | GPU T4 x2, Internet On |
| 04 Konu etiketleme | [banka-yorumlar-04-konu-etiketleme](https://www.kaggle.com/code/sadiyeagirman/banka-yorumlar-04-konu-etiketleme) | 02, 03 | GPU T4 x2, Internet On |

Bu repodaki notebook'lar çıktısız kaynak sürümlerdir. Çalışmış hallerini ve tüm çıktıları Kaggle'da görebilirsiniz. GPU yoksa transformer adımları kendiliğinden atlanır, notebook yine sonuna kadar çalışır.

```
banka-yorumlari-metin-madenciligi/
├── README.md
├── notebooks/        01–04 Kaggle notebook'ları
├── figures/          raporda kullanılan grafikler
├── results/          model karşılaştırması, konu tabloları, yönetici özeti (CSV/MD)
├── data/DATA_CARD.md veri kartı (ham yorum metni repoda yok)
└── requirements.txt
```

## 8. Hakkımda

**Sadiye Ağırman.** Aktüerya bilimleri öğrencisi. Bu proje Veri Madenciliği dersi kapsamında hazırlandı.
LinkedIn: [DOLDUR] · Kaggle: [kaggle.com/sadiyeagirman](https://www.kaggle.com/sadiyeagirman)

*Bu çalışma hiçbir bankayla ilişkili değildir. Analiz herkese açık yorumlar üzerinde, yalnızca eğitim amacıyla yapılmıştır.*
