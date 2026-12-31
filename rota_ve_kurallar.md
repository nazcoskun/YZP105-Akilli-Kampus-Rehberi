# Görev 1: Rota Planlama ve Kural Tabanlı Karar Verme

## Kampüs Haritası Bilgileri
- **Düğümler (Noktalar):** G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri)
- **Çift Yönlü Bağlantılar (Her biri 1 adım):** G–D, G–A, D–K, D–O, A–L, A–O, K–L
- **Senaryo (Çift Grup):** Başlangıç = **G (Giriş)**, Hedef = **K (Kütüphane)**, Kapalı Bağlantı = **D – K**

---

## 1. En Kısa Rota (Tüm Bağlantılar Açıkken)
Tüm bağlantılar açıkken Giriş (G) noktasından Kütüphane (K) noktasına ulaşan en kısa rota:
- **Rota:** `G → D → K`
- **Adım Sayısı:** **2 adım** (`G–D` + `D–K`)

---

## 2. Alternatif En Kısa Rota (`D – K` Bağlantısı Kapalıyken)
`D – K` bağlantısı kapalı olduğunda kullanılabilecek tüm geçerli yollar:
1. `G → A → L → K` (3 adım)
2. `G → A → O → D` (K'ya bağlanan `D–K` kapalı olduğu için çıkmaz yol)
3. `G → D → O → A → L → K` (5 adım)

Bu durumda en kısa alternatif rota:
- **Rota:** `G → A → L → K`
- **Adım Sayısı:** **3 adım** (`G–A` + `A–L` + `L–K`)

---

## 3. BFS ve DFS Algoritmalarının Karşılaştırılması

| Özellik | BFS (Genişlik Öncelikli Arama) | DFS (Derinlik Öncelikli Arama) |
| :--- | :--- | :--- |
| **Çalışma Mantığı** | Başlangıç düğümünden başlayarak önce tüm komşuları katman katman (kuyruk/FIFO yapısı ile) arar. | Bir dal boyunca gidebildiği en derin noktaya kadar ilerler, çıkmaza girince geri döner (yığın/LIFO yapısı ile). |
| **En Kısa Yol Garantisi** | **Evet.** Tüm bağlantı maliyetleri eşit (1 adım) olduğunda hedefe ilk ulaştığı yol kesinlikle en kısa yoldur. | **Hayır.** İlk bulduğu yol çok uzun bir rota olabilir (örneğin `G → D → O → A → L → K` gibi 5 adımlık bir yol bulabilir). |
| **Bellek Kullanımı** | Geniş graf yapılarında daha fazla bellek kullanır. | Genellikle daha az bellek kullanır. |

**Sonuç:** Bu kampüs probleminde her bağlantının maliyeti eşit (1 adım) olduğu ve amaç ziyaretçiyi en az adımda (en kısa rotada) hedefe ulaştırmak olduğu için **BFS algoritması daha uygundur**. BFS, tüm bağlantılar açıkken doğrudan `G → D → K` (2 adım), `D – K` kapalıyken de `G → A → L → K` (3 adım) en kısa rotasını garanti eder.

---

## 4. IF–THEN Karar Kuralları

### Kural 1: Bağlantının Kapalı Olması Durumu
- **IF (Eğer):** Hesaplanan rota üzerindeki bir bağlantı kapalı ise (veya haritada kullanılamaz olarak işaretlendiyse)
- **THEN (O zaman):** O bağlantıyı graf arama uzayından geçici olarak çıkar, kalan açık bağlantılarla BFS algoritmasını yeniden çalıştır ve kullanıcıya kapalı bağlantıyı belirterek alternatif en kısa rotayı öner.

**Senaryomdaki Çalışma Şekli:**
Kullanıcı Giriş (G) noktasından Kütüphane'ye (K) gitmek istediğinde sistem ilk olarak `G → D → K` rotasını görür. Ancak `D – K` bağlantısı kapalı olduğu için Kural 1 devreye girer; `D – K` kenarı graf üzerinden kaldırılır, BFS tekrar çalışır ve kullanıcıya *"D – K bağlantısı şu anda kapalıdır. Alternatif en kısa rota: G → A → L → K (3 adım)."* yanıtı verilir.

### Kural 2: Kullanıcının Hedef Bilgisini Belirtmemesi Durumu
- **IF (Eğer):** Kullanıcı bir yere gitmek istediğini söylüyor ancak geçerli bir hedef nokta (`G, D, A, K, L, O`) belirtmiyorsa
- **THEN (O zaman):** Varsayımda bulunarak rastgele bir rota önerme; kullanıcıya gitmek istediği birimi veya mevcut kampüs noktalarını listeleyerek açıklayıcı soru sor.

**Senaryomdaki Çalışma Şekli:**
Kullanıcı *"Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum."* dediğinde Kural 2 devreye girer. Sistem kullanıcıyı doğrudan Kütüphane'ye (K) veya başka bir yere yönlendirmez; *"Kampüsümüzde şu noktalar bulunmaktadır: Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L), Öğrenci İşleri (O). Hangi birime veya amaçla gitmek istediğinizi belirtir misiniz?"* şeklinde yönlendirici bir soru sorar.
