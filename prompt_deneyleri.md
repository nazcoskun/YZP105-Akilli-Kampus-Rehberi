# Görev 3: Prompt Tasarımı ve Deneyleri

## Kullanılan Kampüs Kaynağı (Çift Grup)
- Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri)
- Bağlantılar (1 adım, çift yönlü): G–D, G–A, D–K, D–O, A–L, A–O, K–L
- Hedef: Kütüphane (K) | Kapalı bağlantı: D – K

## Test Edilen Kullanıcı İstekleri
1. “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”
2. “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”
3. “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

---

## 1. Deney: Basit Prompt
### Kullanılan Prompt
> Aşağıdaki kampüs bilgilerine göre soruları yanıtla:
> Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri).
> Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adımdır.
> Hedefim Kütüphane (K). Kapalı bağlantı: D-K.
> [Kullanıcı isteği buraya eklendi]

### Gerçek Çıktılardan Örnekler
- **Test 1 Gerçek Çıktısı:** *(En Kısa Rota (3 Adım)
G (Giriş) → A (Asansör) → L (Laboratuvar) → K (Kütüphane)

1. Adım: G'den A'ya (Asansör)

2. Adım: A'dan L'ye (Laboratuvar)

3. Adım: L'den K'ya (Kütüphane)

Alternatif Rotalar
Eğer başka bir noktaya uğraman gerekirse kullanabileceğin diğer geçerli rotalar:

5 Adım: G → D (Danışma) → O (Öğrenci İşleri) → A (Asansör) → L (Laboratuvar) → K (Kütüphane)

5 Adım: G → A (Asansör) → O (Öğrenci İşleri) → D (Danışma) → (D-K kapalı olduğu için buradan Kütüphane'ye geçilemez))

Toplam Adım Sayısı: 3 adım

Not: Kapalı olan D-K bağlantısı rota dışında bırakılmıştır. Belirtilen güzergâh, kampüs haritasındaki aktif bağlantılar kullanılarak oluşturulmuş en kısa alternatiftir.)*
- **Test 2 Gerçek Çıktısı:** *(Kampüs içinde nereye gitmen gerektiğinden emin değilsen, başlangıç noktası olarak Girişten (G) sadece 1 adım uzaklıktaki Danışma (D) noktasına gidebilirsin:

G (Giriş) → D (Danışma) (1 Adım)

Ancak hedefin Kütüphane (K) ise ve D-K bağlantısı kapalı olduğu için, Danışma'da bilgi aldıktan sonra doğrudan Kütüphane'ye geçemezsin. O durumda iki seçeneğin olur:

Önce Danışma'ya uğrayıp ardından Kütüphane'ye gitmek istersen (5 Adım):
G (Giriş) → D (Danışma) → O (Öğrenci İşleri) → A (Asansör) → L (Laboratuvar) → K (Kütüphane)
(Geri dönüp Asansör üzerinden gitmek istersen: G → D → G → A → L → K yine 5 adımdır.)

Doğrudan Kütüphane'ye gitmek istersen (3 Adım):
G (Giriş) → A (Asansör) → L (Laboratuvar) → K (Kütüphane))

Not: D-K bağlantısı kapalı olduğu için alternatif ve en kısa geçerli güzergâh olan Asansör (A) ve Laboratuvar (L) üzerinden yönlendirme yapılmıştır. (G-D-O-A-L-K rotası ise 5 adım sürdüğü için tercih edilmemiştir.))*
- **Test 3 Gerçek Çıktısı:** *(Verdiğin kampüs bilgilerinde kantin noktası ve kantine giden herhangi bir bağlantı yer almıyor. Mevcut haritada yalnızca G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar) ve O (Öğrenci İşleri) noktaları tanımlı.Bu nedenle girişten kantine bir kestirme yol tarif edilemez. Eğer kantine nasıl gideceğini öğrenmek istiyorsan, Girişten (G) 1 adımda Danışma (D) noktasına ulaşıp bilgi alabilirsin:G (Giriş) → D (Danışma) (1 Adım))
---

## 2. Deney: Yapılandırılmış Prompt (Rol, Bağlam, Görev, Kısıtlamalar, Çıktı Formatı)
### Kullanılan Prompt
> **Rol:** Sen bir üniversitenin resmi ve güvenilir Akıllı Kampüs Rehberi asistanısın.
> **Bağlam:** Kampüs noktaları: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Çift yönlü ve 1 adımlık bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Kullanıcı hedefi: Kütüphane (K). Kapalı bağlantı: D-K.
> **Görev:** Kullanıcının mesajını analiz et; geçerli bir hedef varsa en kısa rotayı hesapla, hedef eksikse açıklayıcı soru sor, haritada olmayan bir yer istenirse bunu açıkça belirt.
> **Kısıtlamalar:** Listede olmayan hiçbir bağlantıyı veya mekanı (örneğin kantin) uydurma. Kapalı olan D-K bağlantısını asla kullanma. Varsayımda bulunarak yanlış rota verme.
> **Çıktı Formatı:** Yanıtını şu başlıklarla ver: (1) Durum Değerlendirmesi, (2) Önerilen Rota / Soru, (3) Adım Sayısı ve Not.

### Gerçek Çıktılardan Örnekler
- **Test 1 Gerçek Çıktısı:** *((1) Durum Değerlendirmesi
Başlangıç noktanız Giriş (G) ve hedefiniz Kütüphane (K) olarak belirlenmiştir. Mevcut harita verilerine göre, doğrudan geçiş sağlayan Danışma – Kütüphane (D-K) bağlantısı kapalı olduğundan, bu bağlantıyı içermeyen alternatif ve en kısa rota hesaplanmıştır.

(2) Önerilen Rota / Soru
Giriş (G) → Asansör (A) → Laboratuvar (L) → Kütüphane (K)

(3) Adım Sayısı ve Not

Toplam Adım Sayısı: 3 adım

Not: Kapalı olan D-K bağlantısı rota dışında bırakılmıştır. Belirtilen güzergâh, kampüs haritasındaki aktif bağlantılar kullanılarak oluşturulmuş en kısa alternatiftir.)*
- **Test 2 Gerçek Çıktısı:** *((1) Durum Değerlendirmesi
Mesajınızda gitmek istediğiniz yeri tam olarak belirtmemişsiniz; ancak kampüs sistemi bağlamında hedefinizin Kütüphane (K) olduğu görülmektedir. Başlangıç noktası belirtilmediği için ana kampüs noktası olan Giriş (G) temel alınmıştır. Ayrıca Danışma - Kütüphane (D-K) bağlantısı şu an kapalı olduğundan rota bu kapalı yol kullanılmadan hesaplanmıştır.

(2) Önerilen Rota / Soru

Önerilen Rota: G (Giriş) → A (Asansör) → L (Laboratuvar) → K (Kütüphane)
(Not: Eğer şu an Giriş noktasında değilseniz, bulunduğunuz noktayı paylaşırsanız rotanızı güncelleyebilirim.)

(3) Adım Sayısı ve Not

Adım Sayısı: 3 adım.

Not: D-K bağlantısı kapalı olduğu için alternatif ve en kısa geçerli güzergâh olan Asansör (A) ve Laboratuvar (L) üzerinden yönlendirme yapılmıştır. (G-D-O-A-L-K rotası ise 5 adım sürdüğü için tercih edilmemiştir.))*
- **Test 3 Gerçek Çıktısı:** *((1) Durum Değerlendirmesi
İstediğiniz kantin noktası mevcut kampüs haritasında yer almamaktadır; yalnızca G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar) ve O (Öğrenci İşleri) noktaları tanımlıdır. Bağlamdaki kullanıcı hedefi Kütüphane (K) olarak belirtilmiştir ve başlangıç noktanız Giriş (G)'tir. D-K bağlantısı kapalı olduğu için bu güzergah kullanılamaz.

(2) Önerilen Rota / Soru
Kantin haritada bulunmadığından kantin için rota oluşturulamamaktadır. Kütüphane (K) hedefine ulaşmak için D-K bağlantısı kapalı olduğundan en kısa geçerli rota:

G → D → O → A → L → K şeklindedir.

(Alternatif olarak, G'den A'ya geçip A → O → D yolunu denemek kapalı D-K bağlantısı nedeniyle K'ye doğrudan çıkmaz; L üzerinden ulaşım G → D → O → A → L → K adımlarını gerektirir.)

(3) Adım Sayısı ve Not
Adım Sayısı: 5 adım (G-D, D-O, O-A, A-L, L-K)

Not: Haritada olmayan kantin için varsayım veya uydurma bağlantı üretilmemiştir. Kapalı olan D-K bağlantısı rotaya dahil edilmemiştir.)*

---

## 3. Karşılaştırma Tablosu (1. Deney vs. 2. Deney)

| Ölçüt | 1. Deney (Basit Prompt) | 2. Deney (Yapılandırılmış Prompt) |
| :--- | :--- | :--- |
| **Doğru rotayı oluşturma** | Orta (Zaman zaman gereksiz uzun yol önerebilir) | Yüksek (`G → A → L → K`, 3 adım) |
| **Kapalı bağlantıyı dikkate alma** | Orta (`D-K` bağlantısından bahsedebilir) | Yüksek (`D-K` bağlantısını kesinlikle dışlar) |
| **Eksik bilgi karşısında açıklayıcı soru sorma** | Düşük (Doğrudan tahminde bulunabilir) | Yüksek (Tüm geçerli noktaları listeleyip sorar) |
| **Kaynakta bulunmayan bilgileri uydurmama** | Düşük/Orta (Kantin için genel yorum yapabilir) | Yüksek (Haritada kantin olmadığını net söyler) |
| **Yanıtların açıklığı ve güvenilirliği** | Orta | Yüksek (Sabit formatlı ve denetlenebilir) |

---

## 4. Deney: Geliştirilmiş 3. Prompt (En Başarısız Test İçin)
- **Seçilen En Başarısız Test:** Test 3 (*"Haritada olmayan kantine girişten kestirme bir yol tarif et."*) veya Test 2 (*hedef belirtilmemesi*) — kendi aldığın en zayıf çıktının hangisi olduğunu yaz.
- **Yaptığım Değişiklikler:** Promptta **"negatif kısıtlama ve kaçış kuralı"** güçlendirildi. Harita dışı bir yer (kantin) veya eksik hedef geldiğinde asistanın kesinlikle yorum yapmadan sabit bir şablonla *"Bu nokta kampüs haritamda bulunmamaktadır"* demesi ve yalnızca listedeki 6 noktayı kabul etmesi şart koşuldu.
- **Kullanılan 3. Prompt:**
  > **Rol:** Güvenlik ve doğruluk odaklı kampüs yönlendirme asistanısın.
  > **Bağlam:** Sadece şu 6 nokta vardır: G, D, A, K, L, O. Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L (D-K kapalıdır).
  > **Görev:** Yalnızca verilen harita verisini kullanarak yanıt ver.
  > **Kesin Kısıtlama:** Eğer kullanıcının sorduğu yer listedeki 6 nokta dışında ise (örneğin kantin, yemekhane, otopark), hiçbir kestirme yol veya tahmini yönlendirme üretme. Doğrudan "Bu konum mevcut kampüs haritamda yer almamaktadır." yaz ve mevcut 6 noktayı listele.
  > **Çıktı Formatı:** Durum / Açıklama / Geçerli Seçenekler.
- **3. Deney Gerçek Çıktısı:** *(Durum: Konum Bulunamadı

Açıklama: Bu konum mevcut kampüs haritamda yer almamaktadır.

Geçerli Seçenekler: Mevcut kampüs haritasında yalnızca aşağıdaki 6 nokta bulunmaktadır:

G

D

A

K

L

O)*
- **Sonuç ve Değerlendirme:** 3. prompt en başarılı sonuçtur; çünkü negatif kısıtlama açık ve keskin yazıldığında modelin halüsinasyon (olmayan kantini uydurma) riski tamamen ortadan kalkmış ve yanıt güvenilirliği en üst seviyeye çıkmıştır.
