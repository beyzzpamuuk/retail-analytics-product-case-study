# Business & Functional Requirements Document (BRD / FRD)
**Proje Adı:** Global Superstore – Retail Sales & Profitability Analytics Dashboard  
**Doküman Sahibi (IT Business Analyst Adayı / Product Owner Adayı):** Beyza Pamuk  
**Tarih:** Aralık 2026  
**Durum:** Onaylandı (Sprint 1 Kapsamı)

---

## 1. Yönetici Özeti ve Problem Tanımı

### 1.1. Mevcut Durum ve Problem Tanımı (As-Is)
Şirket operasyonlarında satış performansı ağırlıklı olarak toplam ciro (Sales) üzerinden takip edilmekte; alt kategori bazlı kâr marjları ve iskonto politikalarının kârlılığa etkisi bütüncül olarak izlenememektedir. Mevcut veri incelemelerinde; **Masalar (Tables)** gibi yüksek satış hacmine sahip alt kategorilerin şirket genelinde en yüksek toplam zararı ürettiği, ayrıca **%30'un üzerinde iskonto uygulanan 10.361 sipariş satırının %92,5'inin zarar ile sonuçlandığı** tespit edilmiştir *(not: bu bulgu istatistiksel bir ilişkiyi ifade etmekte olup nedensel bir tahmin değildir)*. Karar alıcıların pazar, kategori ve zaman kırılımında bu darboğazları anlık görebileceği merkezi bir analitik aracın bulunmaması, kârsız satışların sürmesine yol açmaktadır.

### 1.2. Hedeflenen Durum (To-Be)
Global Superstore veri setini doğrulayan, tekrarlayan sipariş kayıtlarını tekilleştiren ve yöneticilere pazar, kategori, yıl ve aykırı değer (IQR) filtreleri sunan interaktif bir **Satış ve Kârlılık Analitiği Dashboard'u** devreye alınacaktır. Bu sistem sayesinde karar alıcılar; yüksek ciroya rağmen zarar eden ürün gruplarını, iskonto eşiklerini, kargo modu satış akışlarını ve birlikte satın alınan ürün örüntülerini tek platform üzerinden analiz ederek veri odaklı aksiyon alabilecektir.

### 1.3. İş Hedefleri (Business Objectives)
* **BO-01 (Kârlılık Görünürlüğü):** Tüm pazar ve ürün alt kategorilerinde kâr/zarar dağılımını görünür kılarak toplam zarara en çok yol açan ürün gruplarının %100 oranında tespit edilmesi.
* **BO-02 (İskonto Optimizasyonu):** %30 üzeri iskonto uygulanan siparişlerdeki %92,5'lik zarar oranını düşürmek amacıyla yönetim ekibine iskonto tavan limitlerini yeniden belirleyecek karar desteğinin sağlanması.
* **BO-03 (Veri Güvenilirliği):** Ham verideki mükerrer kayıtların ve tekrarlayan sipariş kimliklerinin (Order ID) otomatik doğrulanarak yönetim raporlarındaki hesaplama hatalarının sıfıra indirilmesi.

---

## 2. Proje Kapsamı ve Paydaş Analizi

### 2.1. Proje Kapsamı (Scope)
* **Kapsam İçi (In-Scope):**
  * **Veri Kapsamı:** 2011–2014 yıllarını kapsayan tarihsel perakende satış verisinin (`superstore.csv`) doğrulanması, mükerrer kayıtların temizlenmesi ve bileşik sepet anahtarlarının (`Basket ID`) üretilmesi.
  * **Dinamik Filtreleme ve KPI İzleme:** Pazar (Market), Ürün Kategorisi, Sipariş Yılı ve uç değer hariç tutma (IQR Outliers) filtrelerine bağlı olarak anlık güncellenen 5 temel KPI kartı (Satış, Kâr, Kâr Marjı, Sipariş Satırı, Tekil Sepet).
  * **Analitik Görselleştirme (4 Bölüm / 9 Grafik):** Coğrafi dağılım (Choropleth), kârlılık ağacı (Treemap), segment dağılımı (Sunburst), kargo modu akışı (Sankey), indirim-zarar analizi (Parallel Coordinates), birlikte satın alma ağı (Network), zarar sıklığı (Violin), korelasyon matrisi (Heatmap) ve zaman serisi trend analizi.
  * **Açıklayıcı Makine Öğrenmesi Modelleri:** İşlem profillerini gruplayan K-Means kümeleme modeli ve kârsız sipariş satırlarını tespit eden Random Forest sınıflandırma modeli.
  * **Raporlama ve Dışa Aktarma:** Her grafiğin alt tablosunun CSV formatında ve yönetici özet raporunun PDF formatında indirilebilmesi.

* **Kapsam Dışı (Out-of-Scope):**
  * 2014 yılı sonrasına (2015–2026) ait güncel satış verilerinin sisteme dahil edilmesi.
  * Canlı ERP, CRM veya veritabanı sistemleriyle gerçek zamanlı (real-time) API entegrasyonu.
  * Farklı ülke para birimleri için döviz kuru dönüşümü (FX conversion); tüm finansal değerler veri setindeki USD standardıyla gösterilecektir.
  * Gelecek dönem satış veya kâr tahmini (Time-Series Forecasting) ve nedensellik (causal inference) garantisi.

### 2.2. Paydaş Analizi (Stakeholders)
| Paydaş / Grup | Rolü | Projedeki Sorumluluğu ve Beklentisi |
| :--- | :--- | :--- |
| **Satış ve Operasyon Yönetimi** *(Global Superstore Karar Alıcıları)* | İş Birimi Sponsoru / Son Kullanıcı | Zarar eden ürün gruplarını ve yüksek iskonto risklerini dashboard üzerinden izleyerek stratejik kararlar almak. |
| **IT İş Analisti (Business Analyst)** | Gereksinim ve Süreç Sahibi | İş problemlerini analiz etmek, BRD/FRD dokümantasyonunu hazırlamak, veri doğrulama kurallarını ve kabul kriterlerini tanımlamak. |
| **Proje Yöneticisi / Product Owner** | Süreç ve Kapsam Yöneticisi | Proje kapsamını, Sprint planlamasını (Jira Backlog) ve teslimat takvimini yönetmek. |
| **Veri Bilimi ve Yazılım Geliştirme Ekibi** *(Developers)* | Teknik Uygulayıcı | Python/Streamlit tabanlı arayüzü, veri işleme algoritmalarını, grafikleri ve ML modellerini gereksinimlere uygun geliştirmek. |
| **Kaggle / Global Superstore Veri Sağlayıcısı** *(Fatih İlhan Dataset)* | Harici Veri Kaynağı | Analiz ve modelleme süreçlerinde kullanılacak tarihsel ham perakende veri setini (`superstore.csv`) sağlamak. |

---

## 3. Süreç Akış Şeması (BPMN 2.0 Workflow)

Sistemin veri yükleme, doğrulama, filtreleme, boş durum (empty state) yönetimi ve rapor dışa aktarma adımları aşağıdaki süreç akışında tanımlanmıştır:

![BPMN Süreç Akış Şeması](cen445_bpmn_workflow.png)

---

## 4. Fonksiyonel Gereksinimler (Functional Requirements)

* **FR-01 (Veri Doğrulama ve Sepet Tekilleştirme):**
  * Sistem, `superstore.csv` dosyasını yüklerken mükerrer satırları ve geçersiz kayıtları (negatif satış, 0–1 aralığı dışındaki iskonto, 1'den küçük sipariş adedi vb.) otomatik olarak temizlemeli ve kaç satırın elendiğini denetim (audit) raporunda göstermelidir.
  * Eksik hedef kâr (Profit) değerlerine hiçbir koşulda yapay ortalama/tahmin ataması (imputation) yapılmamalıdır.
  * Ham veride tekrarlayan sipariş numaraları (`Order ID`) nedeniyle oluşabilecek hatalı sepet sayımlarını önlemek amacıyla sistem; `Country + Order ID + Customer ID + Order Date` bileşiminden tekil bir sepet anahtarı (`Basket ID`) üretmelidir.

* **FR-02 (Dinamik Filtreleme, IQR Aykırı Değer Kontrolü ve Boş Durum Yönetimi):**
  * Kullanıcı sol kontrol panelinden (Sidebar) **Pazar (Market)**, **Ürün Kategorisi** ve **Sipariş Yılı** filtrelerini dinamik olarak değiştirebilmeli; seçimler değiştikçe üst KPI şeridi ve tüm analiz bölümleri anlık güncellenmelidir.
  * Kullanıcı *"Exclude extreme sales (IQR)"* onay kutusunu işaretlediğinde, sistem uç satış değerlerini hesaplamalardan hariç tutmalı ve hariç tutulan sipariş satırı ile satış yüzdesini kullanıcıya uyarı bandı ile bildirmelidir.
  * Kullanıcı *"Reset filters"* butonuna bastığında tüm filtreler tek tıkla varsayılan değerlerine dönmelidir.
  * Seçilen filtrelere uyan hiçbir kayıt kalmadığında sistem hata ekranı (crash) vermemeli; kullanıcıya bilgilendirici bir uyarı ve *"Restore all data"* (Tüm veriyi geri yükle) butonu sunmalıdır.

* **FR-03 (Çok Boyutlu Görselleştirme ve Rapor Dışa Aktarma):**
  * Sistem; Coğrafi Dağılım, Kârlılık Ağacı (Treemap), Segment Dağılımı (Sunburst), Kargo Modu Akışı (Sankey), İndirim-Zarar İlişkisi (Parallel Coordinates), Birlikte Satın Alma Ağı (Network), Zarar Sıklığı (Violin), Korelasyon Matrisi ve Zaman Serisi Trendi olmak üzere **9 interaktif görselleştirme** sunmalıdır.
  * Her grafiğin altında otomatik hesaplanan özet iş bulgusu (Finding) gösterilmeli; kullanıcı ilgili grafiğin alt veri tablosunu inceleyebilmeli ve **CSV** formatında indirebilmelidir.
  * Sol panel üzerinden tek sayfalık yönetici özet raporu **PDF** formatında indirilebilmelidir.

* **FR-04 (Açıklayıcı Makine Öğrenmesi Modelleri):**
  * **İşlem Profili Kümeleme (K-Means):** Kullanıcı küme sayısını ($k = 2 \text{ ile } 6$ arasında) seçebilmeli; sistem satış, kâr ve iskonto değerlerine göre sipariş satırlarını **`Loss-making / high discount`**, **`Core / profitable`** ve **`High-value / profitable`** gibi profillere ayırarak dağılım grafiği ve profil tablosu sunmalıdır.
  * **Kârsızlık Sınıflandırması (Random Forest):** Sistem, geçmiş işlem özelliklerini (satış, iskonto, adet, kargo maliyeti) kullanarak kârsız sipariş satırlarını ($\text{Profit} \le 0$) tespit etmeli; kullanıcıya *"Unseen baskets"* ve *"Future period"* değerlendirme seçenekleri üzerinden doğruluk (Accuracy), kârsız sipariş yakalama oranı (Non-profitable Recall) ve değişken önem düzeylerini (Permutation Importance) göstermelidir.

---

## 5. Fonksiyonel Olmayan Gereksinimler, Varsayımlar ve Kısıtlar

### 5.1. Fonksiyonel Olmayan Gereksinimler (Non-Functional Requirements)
* **NFR-01 (Performans ve Önbellekleme):** Kullanıcı sol kontrol panelinden filtre seçimlerini değiştirdiğinde, tüm KPI kartları ve grafikler önbellekleme (`@st.cache_data`) mekanizması desteğiyle **3 saniye içinde** güncellenmelidir.
* **NFR-02 (Erişilebilirlik ve Görsel Standartlar):** Grafiklerde renk körlüğü dostu kontrast paleti (negatif değerler için Kehribar/Amber `#B65319`, pozitif değerler için Deniz Mavisi/Teal `#007F7A`) kullanılmalı; ayrıca her grafiğin altında klavye ile erişilebilir veri tabloları ve açıklayıcı alt metinler yer almalıdır.
* **NFR-03 (Tekrarlanabilirlik / Reproducibility):** Makine öğrenmesi modelleri (K-Means ve Random Forest) ve örnekleme işlemleri sabit tohum değeri (`seed=42`) ile çalıştırılarak her oturumda tutarlı sonuçlar üretmelidir.

### 5.2. Varsayımlar ve Kısıtlar (Assumptions & Constraints)
* **Varsayım (A-01):** Uygulamanın sorunsuz başlatılabilmesi için `superstore.csv` kaynak dosyasının `app.py` ile aynı kök dizinde bulunduğu ve `requirements.txt` bağımlılıklarının kurulu olduğu varsayılır.
* **Kısıt (C-01 - Harita Çözünürlüğü):** Dünya haritası (`1:110m` ölçek) çözünürlüğü nedeniyle Singapur, Hong Kong, Bahreyn, Barbados, Martinik ve Guadeloupe gibi 6 küçük bölge (tam veri satışlarının ~%0,5'i) harita üzerinde görsel olarak çizilememekte, ancak tüm KPI ve tablo hesaplamalarına dahil edilmektedir.
* **Kısıt (C-02 - Veri ve Tahmin Sınırı):** Sistem 2011–2014 yıllarına ait tarihsel bir perakende veri setini analiz eder; elde edilen bulgular korelasyon ve geçmiş işlem sınıflandırması niteliğindedir, gelecek dönem satış tahmini veya nedensellik garantisi sunmaz.
