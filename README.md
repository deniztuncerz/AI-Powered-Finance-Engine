<div align="center">
  <h1>💸 Money-Tracking: Yapay Zeka Destekli Otonom Finans Motoru</h1>
  <p><em>Otomatik fiş/fatura analizi, akıllı borç simülasyonu ve davranışsal finansal analitik için geliştirilmiş otonom altyapı.</em></p>
</div>

---

## 1. Yönetici Özeti

**Money-Tracking** platformu, akıllı ve çok kiracılı (multi-tenant) bir finansal yönetim ekosistemi olarak tasarlanmıştır. Projenin birincil hedefi, gelişmiş Yapay Zeka (AI) yeteneklerini kullanarak manuel veri girişi zorluklarını tamamen ortadan kaldırmaktır. Sistem; bilgisayarlı görü (computer vision) ve doğal dil işleme (NLP) teknolojilerinden faydalanarak yüklenen medyaları (fiş, fatura, kredi kartı ekstreleri) otonom olarak analiz eder, kritik finansal parametreleri ayıklar ve bu yapılandırılmış veriyi gerçek zamanlı olarak uygulamanın ilgili modüllerine entegre eder. Bu proje, ölçeklenebilirlik, veri güvenliği ve kusursuz yazılım-AI adaptasyonunu ön planda tutarak modern yazılım mühendisliği prensiplerinin kurumsal düzeyde bir temsilini sunmaktadır.

## Ekran Görüntüleri

<div align="center">
  <img src="screenshots/02-dashboard.png" alt="Dashboard" width="800"/>
  <p><em>Ana Finansal Pano (Dashboard)</em></p>
</div>

<details>
<summary><strong>Daha Fazla Ekran Görüntüsü Görüntüle</strong></summary>

<div align="center">
  <img src="screenshots/03-transactions.png" alt="İşlemler" width="800"/>
  <p><em>İşlem ve Gider Yönetimi</em></p>
  
  <img src="screenshots/04-debts.png" alt="Borç Simülatörü" width="800"/>
  <p><em>İnteraktif Borç Simülatörü</em></p>

  <img src="screenshots/05-subscriptions.png" alt="Abonelikler" width="800"/>
  <p><em>Abonelik Yaşam Döngüsü Takibi</em></p>

  <img src="screenshots/06-ocr.png" alt="Yapay Zeka OCR Fatura Analizi" width="800"/>
  <p><em>Yapay Zeka Destekli OCR & Fatura Analizi</em></p>

  <img src="screenshots/01-welcome.png" alt="Açılış Sayfası" width="800"/>
  <p><em>Açılış Sayfası (Landing Page)</em></p>
</div>
</details>

## 2. Sektörel Değer ve Temel Yetkinlikler

Bu mimari tasarım, aşağıdaki temel mühendislik yetkinliklerini sergileyerek kurumsal teknoloji sektörleri (FinTech, SaaS, Savunma vb.) için üretime hazır (production-ready) bir altyapı sunduğumu kanıtlamaktadır:

*   **Otonom Veri Boru Hatları (AI Vision):** Yapılandırılmamış görsel verilerin (fişler, faturalar) sisteme alınıp, Büyük Dil Modelleri (Google Gemini) üzerinden işlenerek insan müdahalesi olmaksızın tip güvenli veritabanı kayıtlarına dönüştürüldüğü kesintisiz bir veri işleme hattı (pipeline) kurgulanmıştır.
*   **İzole Çalışma Alanları & Veri Güvenliği:** PostgreSQL seviyesinde güçlü bir Satır Bazlı Güvenlik (Row Level Security - RLS) ve Workspace (çalışma alanı) tabanlı çok kiracılı mimari uygulanmış, yüksek regülasyona tabi finansal uygulamalar için zorunlu olan kurumsal düzeyde veri izolasyonu sağlanmıştır.
*   **Asenkron İşlem Yönetimi ve Kararlılık:** Uzun süren karmaşık AI çıkarım (inference) görevlerini ana kullanıcı arayüzü iş parçacığını (thread) bloklamadan işleyecek asenkron bir mimari tasarlanmış, ağır hesaplama yükleri altında dahi yüksek erişilebilirlik ve akıcı bir kullanıcı deneyimi garantilenmiştir.
*   **Karmaşık Finansal Modelleme:** Dinamik borç amortismanı, abonelik yaşam döngüsü yönetimi ve karşılaştırmalı finansal simülasyonlar (Snowball - Avalanche ödeme algoritmaları) için algoritmik yazılım yapıları geliştirilmiştir.

## 3. Teknoloji Yığını (Tech Stack)

Sistem; uç bilişim (edge-compute) verimliliği, tip güvenliği (strong typing) ve eşzamanlı (real-time) senkronizasyon odaklı, titizlikle seçilmiş bir teknoloji yığını üzerine inşa edilmiştir.

| Kategori | Teknoloji | Kullanım Amacı |
| :--- | :--- | :--- |
| **Frontend ve Çekirdek** | Next.js 16 (App Router), React 19 | Optimize edilmiş veri iletimi için Sunucu Bileşenleri (RSC) ve güvenli veri mutasyonları için Server Actions. |
| **Yapay Zeka ve ML** | Vercel AI SDK, Google Gemini | Güçlü OCR, anlamsal (semantic) metin analizi ve finansal belgelerin otonom bağlamsal kategorizasyonu. |
| **Backend ve Veritabanı** | PostgreSQL, Supabase | İlişkisel veri modelleme, Edge kimlik doğrulama, RLS ile izolasyon ve RPC (Remote Procedure Call) fonksiyonları. |
| **Durum Yönetimi (State)**| React Query v5 | İstemci tarafı gelişmiş veri önbellekleme (caching), senkronizasyon ve optimistik UI güncellemeleri. |
| **Tasarım ve Arayüz** | Tailwind CSS v4, shadcn/ui | Modern arayüz paradigmalarına uygun, deterministik ve yüksek düzeyde özelleştirilebilir kurumsal UI. |
| **Kalite ve i18n** | TypeScript, Vitest, next-intl | Uçtan uca tip güvenliği, birim testi (unit testing) altyapısı ve sağlam çoklu dil (lokalizasyon) entegrasyonu. |

## 4. Sistem Mimarisi ve İş Akışı

Sistemin veri akışı, özellikle yapay zeka destekli veri çekme (extraction) modülünde maksimum hata toleransı sağlayacak şekilde tasarlanmıştır:

1.  **Veri Girişi ve Edge Yönlendirmesi:** Kullanıcı bir finansal belge (görsel/PDF) yükler. Yüklenen veri Next.js Server Action aracılığıyla yakalanır ve işlem başlamadan önce kullanıcının yetki durumu Edge seviyesinde doğrulanır.
2.  **Çok Modlu (Multimodal) Yapay Zeka İşleme:** Yapılandırılmamış görsel, Vercel AI SDK köprüsü üzerinden Google Gemini görme motoruna aktarılır. Model tarafında yüksek oranda deterministik bir çıktı almak için kesin JSON şeması kısıtlamaları içeren gelişmiş prompt mühendisliği uygulanmıştır.
3.  **Anlamsal Değerlendirme ve Eşleme:** Yapay zeka basit bir OCR (Optik Karakter Tanıma) işleminden fazlasını yaparak Doğal Dil İşleme (NLP) yeteneğiyle bağlamı anlar. İzole edilmiş satıcı isimlerini sistemde tanımlı kategorilere eşler, vergi/KDV oranlarını saptar, kredi taksit yapılarını analiz eder ve net harcama tutarını hesaplar.
4.  **Veri Sanitizasyonu ve Veritabanı Entegrasyonu:** Yapılandırılan AI çıktısı, sıkı Zod şemaları ile doğrulamadan (validation) geçirilir. Başarılı doğrulamaların ardından bu kayıtlar doğrudan ilgili PostgreSQL tablolarına (Harcamalar, Borçlar, Abonelikler) yazılır. Sistemin güvenliği veritabanı düzeyindeki RLS kuralları ile kalıcı olarak korunur.
5.  **Önbellek (Cache) İptali ve Eşzamanlı UI:** Veritabanı işleminin başarıyla tamamlanmasının ardından React Query önbellekleri iptal edilir ve panoda (dashboard) analiz edilen finansal veriyi anında yansıtan "optimistic" bir UI güncellemesi tetiklenir.

## 5. Kritik Mühendislik Çözümleri

Geliştirme sürecinde endüstri standartları uygulanarak çeşitli zorlu mimari darboğazlar aşılmıştır:

*   **AI API Limitasyon ve Hata Yönetimi:** Aşırı yoğun OCR işleme görevleri sırasında harici hizmet sağlayıcıların oran limitlerini (rate limits) ve geçici hatalarını yönetmek amacıyla deneme (retry) mekanizmaları ve üssel geri çekilme (exponential backoff) stratejileri sisteme entegre edilmiştir.
*   **Durum (State) Yönetimi ve Bellek Optimizasyonu:** İnteraktif Borç Simülatörü'ndeki karmaşık istemci-tarafı bilgisini (state) içeren diziler, derin bellek önbellekleme (memoization) teknikleriyle optimize edilmiş, döngüsel algoritmik hesaplamalar sırasında gereksiz React render işlemleri önlenmiştir.
*   **Veritabanında Atomik İşlemler:** Yeni bir çalışma alanı (workspace) oluşturulması, sınır kurallarının atanması ve varsayılan ilişkisel kategorilerin sıfırdan oluşturulması gibi çoklu tablo yazım işleri (multi-table insertions), atomikliği korumak ve yarış durumlarını (race conditions) ortadan kaldırmak için Postgres Saklı Yordam (RPC) komutlarıyla çözülmüştür.

## 6. Proje Ağacı (Repository Structure)

Uygulamanın fiziksel mimarisi, alan odaklı sorumluluk ayrımı (domain-driven separation of concerns) metodolojisini uygulayan Next.js App Router standartlarına katı bir şekilde bağlıdır.

```tree
money-tracking/
├── src/
│   ├── app/
│   │   ├── (auth)/             # Kimlik doğrulama bağlamı ve güvenli kullanıcı girişi döngüsü
│   │   ├── (dashboard)/        # Korumalı ana uygulama bölümü (İşlemler, Borçlar, Simülatör)
│   │   └── api/                # RESTful uç noktaları ve Sunucusuz (Serverless) yönlendirmeler
│   ├── components/             # Yeniden kullanılabilir, atomik UI bileşenleri
│   ├── lib/
│   │   ├── db/                 # Veritabanı bağlantı havuzu ve tablolar
│   │   ├── services/           # Çerçeveden (framework) bağımsız iş/domain mantığı
│   │   └── auth/               # Edge düzeyinde ara yazılımlar ve JWT oturum doğrulama
│   ├── hooks/                  # Kapsüllenmiş mantıksal ve durumsal (stateful) React hook'ları
│   └── messages/               # Lokalizasyon (i18n) çeviri dosyaları (en, tr)
├── supabase/
│   └── migrations/             # Versiyon kontrollü SQL şemaları ve Satır Güvenlik kuralları
├── package.json                # Proje bağımlılıkları ve Node scriptleri
└── next.config.ts              # Çekirdek framework derleme ve routing konfigürasyonları
```

## 7. Gelecek Yol Haritası (Future Roadmap)

Sistem, yatay ölçeklenebilirlik göz önünde bulundurularak tasarlanmıştır. Planlanan temel mimari evrimler şunlardır:

*   **Asenkron Mesaj Kuyrukları:** AI ve OCR görüntü işleme görevlerinin gecikmelerini (latency), kullanıcı arayüzü etkileşiminden tamamen izole etmek adına işlemleri Redis/Kafka gibi dağıtık asenkron kuyruklara taşıma.
*   **Otonom CRON İşlemleri:** Düzenli aboneliklerin arka planda sunucu bazlı kontrolü ve gecikmiş borç taksitlerine programlanabilir ceza/faiz yansıtılması için `pg_cron` eklentilerinin entegre edilmesi.
*   **Çok Kanallı Ajan (Agent) Entegrasyonu:** WhatsApp veya Telegram üzerinden yalnızca yapılandırılmamış metin/ses ile masraf girişi yapabilen "headless" mesajlaşma asistanı köprüsü inşası.
*   **Kestirimci Analitik Zekası:** Geçmiş kullanıcı verilerinin istatistiksel trendlerini kullanarak gerçek zamanlı nakit akışı tahminleri üretecek, cihaz-içi (on-device) hafifletilmiş bir makine öğrenimi modelinin eğitilmesi.


---

> 🔒 **Gizlilik ve Kod Erişimi Notu:**  
> *Ticari/Akademik kısıtlamalar nedeniyle bu projenin kaynak kodları gizli bir depoda (private repository) tutulmaktadır. Bu depo, sistemin mimari özetini ve teknik yetkinlikleri sergilemek amacıyla dışa açık (public) olarak oluşturulmuştur.*
