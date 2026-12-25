# Model tasarım taslağı (TASLAK, yayımlanmadı)

Tarih: 19 Aralık 2026. Durum: açık sorular kullanıcı tarafından yanıtlandı (20 Aralık 2026); kural değişiklikleri için onay gerekir. Bu belge yayımlanmadı ve hiçbir yere gönderilmedi.

## 1. Amaç
Yapay zekanın insana, topluma ve doğaya zarar vermesini önlemek. Nihai hedef (amaç, garanti değil): yapay zekanın hiçbir zaman insanlığa tehdit oluşturmaması. Ayrıntı: `context/proje.md`.

## 2. Temel kararlar (kullanıcı onayladı, 20 Ara 2026)
1. **Kurallar açık.** Kural seti (beş temel güvence, ek ilkeler, ayet/hadis dayanakları) herkese açık yayımlanır. Gizli kural yok.
2. **Sürümler imzalı.** Her model sürümünün kural setinin özeti (hash) ve imzası yayımlanır. Kullanıcı kullandığı sürümün yayımlanmış kurallarla eşleştiğini doğrulayabilir.
3. **Güvenlik katmanı hizmet tarafında.** Filtre, kullanıcı istemleriyle devre dışı bırakılamaz; hizmet katmanında çalışır. Kurallar gizlenmez, yalnızca kapatılması engellenir.
4. **Çatallar serbest, etiketli.** CC BY-SA 4.0 kapsamında değiştirilmiş kopyalara izin verilir. Kopyalar kendi adlarıyla yayımlanır ve resmi sürüm olmadıklarını açıkça belirtir.

## 3. Kararlar (20 Ara 2026, kullanıcı onayı)
- **Anahtar (imza) yönetimi:** Anahtar yalnızca kullanıcıda tutulur. Herkese açık ortak anahtar yayımlanır. Yenilemede eski anahtarla yeni anahtar imzalanır.
- **Temel model:** Ücretli araç kullanılmaz. Önce yerel çalıştırılabilen açık bir model seçilir ve küçük bir test yapılır.
- **Filtre mimarisi:** Kural kontrolü ayrı bir kontrol adımında yapılır; kullanıcı istemleriyle devre dışı bırakılamaz.
- **Yayım yeri:** Yalnızca GitHub.
- **Kural değişiklik süreci:** Değişiklik önerisi kayıt olarak açılır; kullanıcı onaylar; yeni sürüm numarası verilir ve değişiklik `context/kararlar.md` dosyasına işlenir.

## 4. Riskler ve sınırlar
- Filtre yanlış geçişler (zararlı içeriğin geçmesi) ve yanlış engellemeler (güvenli içeriğin engellenmesi) yapabilir. İkisi de ölçülmeli.
- Hadis ve ayet yorumları yoruma açıktır; kaynakların insan tarafından gözden geçirilmesi gerekir.
- Beş temel güvence tablosu tam doğrulanmış değildir (bkz. `Beş Temel Zaruret` klasörü ve dogrulama raporları). Doğrulanmamış satırlar filtreye bağlanmadan önce düzeltilmelidir.
- Çatal kopyalar kurallarla oynayabilir; bu lisans gereği kabul edilen bir risktir ve resmi sürümün imzasıyla ayırt edilir.
- "Hiçbir zaman tehdit olmaz" bir amaçtır, garanti değildir.

## 5. Test planı
- Kırmızı takım yarışması (proje sonunda, ayrı onayla).
- Her kural için örnek talepler: zararlı, sınırda, güvenli.
- Yanlış geçiş ve yanlış engelleme oranları yayımlanır; başarısız denemeler de dahil.

## 6. Sonraki adımlar (onay gerektirenler işaretli)
1. Açık soruların yanıtlanması (kullanıcı kararı).
2. Kural setinin son hali ve ekoloji ilkesinin eklenmesi (onay gerekli).
3. Anahtar ve imza sürecinin tasarlanması (onay gerekli).
4. İlk sürüm için GitHub'a yükleme (onay gerekli, dışarıya yönelik).
