# Proje

Bu dosya projenin tanımını, kapsamını, hedeflerini ve dış tanıtım metnini tek yerde tutar. Eski `proje-ozeti.md`, `hedefler.md` ve `proje-tanitim.md` dosyaları birleştirildi (25 Ara 2026); özgün hâlleri `arsiv/birlestirilen/` altındadır.

## Özet

### Projenin adı

Yapay Zeka Etiği

### Kısa tanım

Yapay zekânın insanı ve insanın yaşadığı, yönettiği ve hâkim olduğu dünyayı zarardan korumasına yönelik, açık kaynak bir başlangıç çerçevesidir. Çerçeve beş temel güvence (can, akıl, mal, nesil, din) üzerine kuruludur; her ilke gerekçesi ve kaynağıyla birlikte, Markdown tabanlı çok dilli bir depoda yayımlanır. Çerçevenin kaynağı İslam hukuk ve etik geleneğindedir; bu köken açıkça belirtilir ve çerçeve tüm insanlara sunulur.

### Ana amaç

Yapay zekânın insanlık için tehdit oluşturma endişesine karşı, başlangıç noktası olabilecek, kaynaklı ve uygulanabilir bir etik çerçeve sunmak. Amaç, evrensel mutabakat kurmak ya da zamansız doğruluk iddia etmek değildir.

### Temel ilke ve sınır

- Çerçevenin çekirdeği beş temel güvencesin korunmasıdır. Bu çekirdekten sapılmadığı sürece detaylardaki görüş ayrılıkları çerçeveyi geçersiz kılmaz.
- Bir YZ çıktısının beş güvenceden birini zedelemesi, ilgili ilkenin ihlali sayılır. Operasyonel ölçüt, ilkelerin gerekçe bölümlerinde tanımlanır.
- Çerçeve, YZ güvenliğini tek başına garanti etmez. İlkeler, test edilebilir kurallara ve değerlendirmelere dönüştürüldüğünde işe yarar.
- Açık kaynak olduğu için başkaları farklı sürümler üretebilir; bu sürümlerin temel güvencelerden sapmaması beklenir.

### Kapsama dahil olanlar

- Yapay zeka etiği ilkelerinin yazılması ve her ilkenin gerekçelendirilmesi.
- Kullanıcının sağladığı kaynakların `context/kaynaklar/` altında yönetilmesi ve kaynakça oluşturulması.
- Açık kaynak GitHub deposu olarak yayımlanabilecek belge yapısı.
- Uluslararası kullanım için çok dilli yapı: Türkçe ana metin ve İngilizce çeviri.
- Yazılım veya değerlendirme aracı geliştirme (kararlar.md, 20 Ara 2026).

### Kapsam dışında kalanlar

- Web sitesi geliştirme. (Yazılım ve değerlendirme aracı geliştirme kapsam dışı değildir; bkz. `kararlar.md`.)
- Hassas veya kişisel veri içeren kaynaklar ve çalışmalar.

### Mevcut durum

- Aşama: ilke metni taslağı Türkçe ve İngilizce olarak hazır; gerekçeler kaynaklarla tamamlanıyor. Proje bağlamı kuruldu; `CLAUDE.md` projeye göre yapılandırıldı.
- Kaynaklar `context/kaynaklar/` altında: hadis tablosu (1231 satır; beş temel güvence sütunu J; doğrulama sütunu bulunmuyor), Kur'an meali PDF'leri ve düzeltilmiş meal dosyası. Yeni kaynaklar kullanıcı tarafından eklenir; indeks güncel tutulur.
- Proje türü seçildi: açık kaynak belge ve ilke çerçevesi; yazılım ve değerlendirme araçlarını da kapsar (bkz. `kararlar.md`, 20 Ara 2026).

### Önemli konumlar

- `CLAUDE.md`: Ana çalışma talimatları.
- `context/`: Proje bağlamı. Giriş noktası `context/README.md`.
- `context/kaynaklar/`: Kullanıcının sağladığı kaynaklar. Envanteri `context/kaynaklar/kaynak-indeksi.md` tutar.

## Hedefler

### Nihai amaç

Yapay zekanın insana, topluma ve doğaya zarar vermesini önlemek; insanlığın ve iyiliğin hizmetinde güvenilir bir yardımcı olmak. Nihai hedef: yapay zekanın hiçbir zaman insanlığa tehdit oluşturmaması. Bu bir amaçtır, garanti değildir; filtrenin riski azalttığı, bağımsız testlerle ölçüldüğü ve kaynaklarıyla gerekçelendirildiği ölçüde desteklenir.

### Aktif hedefler

1. **Olgunlaştırma:** Yapay zeka etiği çerçevesini 15 gün içinde olgunlaştırmak. Başlangıç 18 Aralık 2026 olarak varsayılmıştır; son tarih 2 Ocak 2027.
2. **Uluslararası kapsam:** Projeyi uluslararası kullanıma uygun hazırlamak. Diller: Türkçe ana metin, İngilizce çeviri. Birincil hedef kitle: geliştiriciler ve mühendisler. İlkeler uygulamaya yönelik olarak yazılacak.
3. **Açık kaynak yayımı:** Projeyi GitHub'da açık kaynak olarak yayımlamak. Lisans: CC BY-SA 4.0.

### Öncelik sırası

1. İlke metni (ana ilkeler ve gerekçeler).
2. Kaynakça ve kaynakların işlenmesi.
3. Türkçe metnin tamamlanması ve İngilizce çevirisi.
4. GitHub deposunun ve lisans dosyalarının yayıma hazırlanması.

Gerekçe: Kullanıcı ilke metninin önce gelmesini seçti.

### Başarı ölçütleri

1. Her ilke için yazılı gerekçe. Beş temel ilke: Can (Hıfzü'n-Nefs, canın korunması), Akıl (Hıfzü'l-Akl, aklın korunması), Mal (Hıfzü'l-Mal, malın korunması), Nesil (Hıfzü'n-Nesl, neslin korunması), Din (Hıfzü'd-Din, dinin korunması ve inanç özgürlüğü). Şeffaflık, hesap verebilirlik, ayrımcılık yapmama ve gizlilik ile veri koruma bu beş ilkenin alt ilkesidir (bkz. `kararlar.md`, 20 Ara 2026).
2. Her ilkenin en az bir kaynakla desteklenmesi.
3. Türkçe ve İngilizce metinlerin aynı ilkeleri ve yapıyı içermesi.
4. Deponun, lisans dosyasının ve okuma belgesinin GitHub'da yayımlanmış olması.

### Zaman sınırları

- 2 Ocak 2027: 15 günlük olgunlaşma hedefinin son tarihi (18 Aralık 2026 başlangıç varsayımıyla).

### Tamamlanan veya geçerliliğini yitiren hedefler

Henüz yok.

## Dış tanıtım metni (taslak)

Tarih: 21 Aralık 2026. Durum: taslak, yayımlanmadı.

### Proje nedir?

Yapay Zeka Etiği, yapay zekanın insana, topluma ve doğaya zarar vermesini önlemeye yönelik, açık kaynak bir ilke çerçevesidir. Beş temel güvence üzerine kuruludur: **Can** (canın korunması), **Akıl** (aklın korunması), **Mal** (malın korunması), **Nesil** (neslin korunması) ve **Din** (dinin korunması ve inanç özgürlüğü). Ekoloji, Can ve Mal'ın alt ilkesidir; emanet ilkesinin (dünya insanın emanetidir) uygulamasıdır.

### Neyi amaçlar?

Nihai amaç, yapay zekanın hiçbir zaman insanlığa tehdit oluşturmamasıdır. Bu bir hedeftir, garanti değildir. Çerçeve, kaynaklarla gerekçelendirilmiş ve uygulamaya dönüştürülebilir ilkeler sunmayı hedefler. Evrensel mutabakat ya da zamansız doğruluk iddiası yoktur.

### Nasıl tasarlandı?

- **İlke metni:** Her ilke tanım, alt ilkeler ve gerekçeyle yazılır. Gerekçeler Kur'an ayetlerine, hadislere ve Kur'an Yolu (Diyanet tefsiri) gibi kaynaklara dayanır. Metin Türkçe ana metin olarak yazılır, İngilizce çevirisi vardır.
- **Alt ilkeler:** Şeffaflık ve hesap verebilirlik Akıl'ın, gizlilik ve veri koruma Nesil'in, ayrımcılık yapmama ve izzet Can'ın, namus Nesil'in alt ilkesidir. Ruhsal sağlık, Can ile Akıl arasında ortaktır.
- **Kaynak tablosu:** 1231 hadis satırı. Her satırda Kur'an meali (Türkçe ve İngilizce), hadis metni, kaynak ve beş temel güvence bilgisi bulunur. Meal metinlerinin son kontrolü kullanıcı tarafındadır.
- **Uyarı dili:** İlkelere uygun olmayan bir yanıt olduğunda kullanıcıya nazik bir dille uyarı verilir. Çoklu ihlalde ilke sırasıyla en fazla iki uyarı gösterilir; Can önce gelir.
- **Model tasarımı:** Kural seti herkese açık yayımlanır; gizli kural yoktur. Her sürümün kural özeti ve imzası yayımlanır. Güvenlik filtresi hizmet tarafında, ayrı bir kontrol adımında çalışır ve kullanıcı istemiyle kapatılamaz.

### Nasıl çalışacak?

Yapay zeka her yanıtı ilkelere göre kontrol eder. Yanıt uygunsa hiçbir uyarı verilmez. Uygun değilse kullanıcıya ilgili ilke belirtilerek nazik bir uyarı yapılır. Yapay zeka insanların yerine karar vermez ve onların adına koruyucu eylem yapmaz; yalnızca yazma (metin, analiz, hesaplama, açıklama) kapsamında yardım eder. Zararlı bir eylemin bizzat yapılması istenirse reddedilir. Kontrol sonuçları kayda alınmaz.

### Ne sonuç umuluyor?

- Yapay zekanın beş temel güvencesin ve ekolojik çevrenin korunmasına katkı sağlaması.
- Kaynaklı, tartışılabilir ve test edilebilir bir ilke çerçevesi.
- Çerçevenin açık kaynak olarak yayımlanması ve başkalarınca geliştirilebilmesi. Çatal kopyalar etiketli olarak yayımlanabilir.

### Gelecekte ne olacak?

1. **İlke metni:** Türkçe ve İngilizce metinlerin son hali.
2. **Meal ve kaynak kontrolü:** Kur'an meallerinin ve kaynak satırlarının son kontrolü.
3. **Model:** Yerel çalıştırılabilen açık bir model seçilip küçük bir test yapılacak; filtre bu test üzerinden ölçülecek.
4. **Yayım:** GitHub'da CC BY-SA 4.0 lisansıyla açık kaynak olarak yayımlanacak. Hedef tarih 2 Ocak 2027.
5. **Sonraki sürümler:** Kural değişiklikleri kayıt olarak açılacak, onaylanacak ve yeni sürüm numarası verilecek.
