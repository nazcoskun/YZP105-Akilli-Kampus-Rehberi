# Görev 4: Bireysel Değerlendirme Soruları

## 1. Tabela tanıma işlemi için hangi makine öğrenmesi türü kullanılabilir?
**Denetimli öğrenme (Supervised Learning)** altında yer alan **görüntü sınıflandırma (Image Classification)** türü kullanılır. Modele önceden etiketlenmiş tabela fotoğrafları (örneğin `Kütüphane`, `Laboratuvar`, `Öğrenci İşleri`) verilerek yeni bir fotoğraf gördüğünde hangi sınıfa ait olduğunu tahmin etmesi öğretilir.

## 2. CNN ve aktarımlı öğrenme bu sistemde nasıl kullanılabilir?
- **CNN (Evrişimli Sinir Ağları):** Görüntülerdeki kenar, köşe, renk, şekil ve sembol gibi görsel özellikleri otomatik olarak çıkararak yön tabelalarını birbirinden ayırt etmede kullanılır.
- **Aktarımlı Öğrenme (Transfer Learning):** Sıfırdan milyonlarca fotoğraf ile model eğitmek yerine, önceden eğitilmiş bir CNN modelinin (örneğin ResNet, MobileNet) görsel algılama katmanları alınır ve yalnızca son katmanı bizim kampüsümüzdeki tabelalarla yeniden eğitilir. Böylece çok daha az veriyle ve hızlı şekilde yüksek doğruluk elde edilir.

## 3. 1966 yılında geliştirilen ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark nedir?
ELIZA, önceden elle yazılmış katı **kural ve anahtar kelime eşleştirme** şablonlarıyla çalışan, kelimelerin anlamını kavramadan kalıp yanıtlar üreten bir programdı. Günümüzdeki büyük dil modelleri (LLM) ise milyarlarca veri üzerinde derin öğrenme ile eğitilmiş, bağlamı, dilbilgisini ve kullanıcı niyetini çok daha esnek anlayabilen olasılıksal sistemlerdir.

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?
- Kesin ve değişmeyen **rota hesaplama** kurallarında (örneğin `D–K` kapalıysa bu yolu asla kullanmama).
- **Güvenlik ve veri sınırlandırmalarında** (haritada olmayan mekanlar için rota uydurmama).
- **Eksik bilgi kontrolünde** (hedef girilmediyse her seferinde mutlaka açıklayıcı soru sorma).
- **Eşik değer kararlarında** (güven skoru %80 altındaysa otomatik olarak insan kontrolüne yönlendirme).

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?
- Kesin harita verilerini (RAG / kaynak metin olarak) modele doğrudan bağlamak ve negatif kısıtlamalar eklemek.
- Grafik algoritmalarını (BFS gibi) kural tabanlı doğrulayıcı olarak kullanmak.
- Tabela tanıma çıktılarında güven skoru eşiği (%80 gibi) koyarak düşük güvenli tahminleri insan onayına düşürmek.
- Güncel olmayan veya kapalı yolları anlık olarak veri tabanında işaretlemek.

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?
- Kullanıcıdan gereksiz kişisel veri (kimlik numarası, isim, sürekli konum geçmişi) toplanmamalıdır (**veri minimizasyonu**).
- Kampüs içi sorgular anonim olarak işlenmeli ve oturum sonunda silinmelidir.
- İletişim ve veri saklama süreçlerinde şifreleme kullanılmalı, kamera görüntülerinde ziyaretçilerin yüzleri bulanıklaştırılmalıdır.

## 7. Gerçekleştirdiğiniz deneylerde karşılaştığınız en önemli hata nedir?
Basit prompt kullanıldığında modelin kısıtlamaları yeterince katı uygulayamaması; eksik bilgi (hedef belirtilmemesi) durumunda tahminde bulunmaya yatkın olması veya haritada olmayan "kantin" gibi bir mekan sorulduğunda kaynak dışına çıkıp genel/uydurma yönlendirme üretme eğilimi (halüsinasyon) göstermesidir. Ayrıca model analizinde (Örnek 2), yüksek güven skoruna (%84) rağmen yanlış sınıf tahmini yapılması sistem güvenilirliği açısından en kritik risk olarak görülmüştür.

## 8. Sistemin hangi durumlarda insan kontrolüne ihtiyaç duyacağını açıklayınız.
- Tabela tanıma modelinin güven skorunun belirlenen eşiğin (%80) altında kaldığı durumlarda (Örnek 4: %55 ve Örnek 6: %52 gibi).
- Haritada bulunmayan veya yeni açılmış/geçici olarak değişmiş bir birim sorulduğunda.
- Acil durum yönlendirmelerinde (yangın, tahliye, sağlık) veya kullanıcının birden fazla kez başarısız/belirsiz yanıt aldığı durumlarda.
