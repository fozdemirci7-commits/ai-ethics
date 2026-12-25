# Proje Bağlamı Haritası

Bu dosya `context/` klasörünün ana haritasıdır. Proje bağlamını tek başına tekrar etmez; hangi bilginin nerede olduğunu ve ne zaman okunacağını gösterir.

## Okuma düzeni

### Her görevde oku

- `proje.md`: Projenin ne olduğunu, kapsamını, hedeflerini ve mevcut durumunu anlamak için.
- `kurallar-ve-sinirlar.md`: Her çalışmada geçerli sınırları ve zorunlu kuralları uygulamak için.

### Göreve göre oku

- `kararlar.md`: Yeni karar alınırken, önceki bir karar sorgulanırken veya çelişki ihtimali varsa.
- `kaynaklar/kaynak-indeksi.md`: Kaynak, bağlantı, kaynak klasörleri veya kaynak ekleme süreci gerektiğinde.

## Mevcut bağlam haritası

| Konum | İçeriği | Ne zaman okunmalı? |
|---|---|---|
| `proje.md` | Projenin tanımı, kapsamı, hedefleri, öncelikleri, başarı ölçütleri ve dış tanıtım metni | Her görevde; planlama ve önceliklendirmede |
| `kurallar-ve-sinirlar.md` | Kalıcı kurallar, sınırlar, yasaklar ve yetki gerektiren alanlar | Her görevde |
| `kararlar.md` | Kesinleşmiş kararlar, gerekçeleri ve durumları | Karar veya değişiklik öncesinde |
| `kaynaklar/kaynak-indeksi.md` | Kaynak envanteri, çevrim içi bağlantılar, kaynak klasörleri ve kaynak ekleme süreci | Kanıt, kaynak veya bağlantı aranırken; kaynak işlemlerinde |

Proje dosyalarının tamamı için bkz. `../CLAUDE.md` ve `../DEVIR.md`.

## Yeni bağlam dosyası ekleme

Dosya isimleri zorunlu değildir. Yeni bir bağlam dosyası gerektiğinde önce mevcut dosyalardan hiçbirinin amacına uymadığı kontrol edilir; sonra dosya oluşturulup bu haritaya eklenir.

Yeni bir bağlam dosyası eklendiğinde:

1. Dosyaya açık ve anlaşılır bir ad ver.
2. Dosyanın başında amacını belirt.
3. Dosyayı bu haritaya ekle.
4. Haritada ne içerdiğini ve hangi durumda okunacağını yaz.
5. Dosya taşınır, yeniden adlandırılır, amacı değişir veya silinirse haritayı aynı işlemde güncelle.

Bir dosyanın yalnızca içeriği güncellendiyse ve amacı değişmediyse haritayı değiştirmek gerekmez.

## Haritalama ilkesi

- `context/` içindeki her anlamlı bağlam dosyası bu ana haritadan doğrudan veya bir alt `README.md` üzerinden ulaşılabilir olmalıdır.
- Ana haritada tek tek ham kaynaklar listelenmez; onların envanteri `kaynaklar/kaynak-indeksi.md` içinde tutulur.
- Haritada bulunmayan dosyalar kalıcı proje bağlamının güvenilir bir parçası kabul edilmeden önce incelenmelidir.
- Çelişkili veya eski bilgi fark edilirse sessizce değiştirilmemeli; kullanıcıya bildirilmelidir.

## Güncelleme ilkesi

- Kesinleşen kalıcı bilgiler ilgili mevcut dosyaya işlenir.
- Geçici fikirler, reddedilmiş seçenekler ve doğrulanmamış varsayımlar kalıcı bağlama eklenmez.
- Yeni dosya yalnızca mevcut dosyalardan hiçbirinin amacına uymuyorsa oluşturulur.
- Bağlamın tamamı her görevde denetlenmez; kullanıcı “bağlamı denetle” dediğinde kapsamlı denetim yapılır.

