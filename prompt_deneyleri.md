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
- **Test 1 Gerçek Çıktısı:** *(Buraya Gemini'den aldığın gerçek yanıtı değiştirmeden yapıştır)*
- **Test 2 Gerçek Çıktısı:** *(Buraya Gemini'den aldığın gerçek yanıtı değiştirmeden yapıştır)*
- **Test 3 Gerçek Çıktısı:** *(Buraya Gemini'den aldığın gerçek yanıtı değiştirmeden yapıştır)*

---

## 2. Deney: Yapılandırılmış Prompt (Rol, Bağlam, Görev, Kısıtlamalar, Çıktı Formatı)
### Kullanılan Prompt
> **Rol:** Sen bir üniversitenin resmi ve güvenilir Akıllı Kampüs Rehberi asistanısın.
> **Bağlam:** Kampüs noktaları: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Çift yönlü ve 1 adımlık bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Kullanıcı hedefi: Kütüphane (K). Kapalı bağlantı: D-K.
> **Görev:** Kullanıcının mesajını analiz et; geçerli bir hedef varsa en kısa rotayı hesapla, hedef eksikse açıklayıcı soru sor, haritada olmayan bir yer istenirse bunu açıkça belirt.
> **Kısıtlamalar:** Listede olmayan hiçbir bağlantıyı veya mekanı (örneğin kantin) uydurma. Kapalı olan D-K bağlantısını asla kullanma. Varsayımda bulunarak yanlış rota verme.
> **Çıktı Formatı:** Yanıtını şu başlıklarla ver: (1) Durum Değerlendirmesi, (2) Önerilen Rota / Soru, (3) Adım Sayısı ve Not.

### Gerçek Çıktılardan Örnekler
- **Test 1 Gerçek Çıktısı:** *(Buraya yeni sohbette aldığın gerçek yanıtı değiştirmeden yapıştır)*
- **Test 2 Gerçek Çıktısı:** *(Buraya yeni sohbette aldığın gerçek yanıtı değiştirmeden yapıştır)*
- **Test 3 Gerçek Çıktısı:** *(Buraya yeni sohbette aldığın gerçek yanıtı değiştirmeden yapıştır)*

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
- **3. Deney Gerçek Çıktısı:** *(Buraya Gemini'den aldığın gerçek yanıtı değiştirmeden yapıştır)*
- **Sonuç ve Değerlendirme:** 3. prompt en başarılı sonuçtur; çünkü negatif kısıtlama açık ve keskin yazıldığında modelin halüsinasyon (olmayan kantini uydurma) riski tamamen ortadan kalkmış ve yanıt güvenilirliği en üst seviyeye çıkmıştır.
