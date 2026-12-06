# AlwaysEncryptedDemo (.NET 10)

SQL Server 2025 **Always Encrypted**'ı tamamen **yerel** (Azure ya da Windows sertifika deposu
olmadan) gösteren, `dotnet build` ile hatasız derlenen örnek (kitap Bölüm 7.6).

Column Master Key olarak self-signed bir RSA sertifikası, `Microsoft.Data.SqlClient`'ta özel bir
`SqlColumnEncryptionKeyStoreProvider` ile kullanılır. İstemci Ssn kolonunu şifreleyip yazar ve
deşifre okur; anahtarı olmayan düz bir sorgu yalnızca ciphertext görür.

```bash
export SQL_CONN="Server=localhost,14333;Database=DevBook;User Id=sa;Password=<SA_PAROLASI>;Encrypt=True;TrustServerCertificate=True;Column Encryption Setting=Enabled"
dotnet run
```

`<SA_PAROLASI>` yerine kendi parolanı yaz. Port ve veritabanı adını ortamına göre değiştir.

İlk çalıştırmada `cmk.pfx` (self-signed CMK) üretilir ve yerelde kalır, depoya **eklenmez**.

## İlk kurulum, tekrar çalıştırma ve sıfırlama

Program her çalıştığında önce hedef sunucuyu ve veritabanını yazar, sonra `CMK1`, `CEK1` ve `dbo.Patients` nesnelerinin durumuna bakar.

| Durum | `dotnet run` davranışı |
| --- | --- |
| Üç nesne de yok (ilk kurulum) | Anahtarları ve tabloyu oluşturur, iki demo kaydı ekler. |
| Üç nesne de var | Hiçbir şeyi silmez. Demo kayıtları yoksa ekler, varsa dokunmaz. Sizin eklediğiniz ya da değiştirdiğiniz satırlar korunur. |
| Üç nesne var ama `cmk.pfx` yok | `CEK1` bu anahtar olmadan açılamaz. Hiçbir şey silmeden hata verip çıkar (çıkış kodu 2). |
| Nesnelerin bir kısmı var (yarım kurulum) | Hiçbir şey silmeden hata verip çıkar (çıkış kodu 2). |

Her çalıştırmada ayrıca şifreli yazma ve okuma sınanır. Rastgele bir `Ssn` değeriyle geçici bir satır eklenir, eşitlik aramasıyla geri okunur ve işlem geri alınır, tabloda iz kalmaz.

Sıfırlama yıkıcıdır ve yalnızca açık bir seçenekle çalışır:

```bash
dotnet run -- --reset
```

`--reset`, bağlantı dizesindeki veritabanında şunları siler ve yeniden oluşturur: `dbo.Patients` tablosu (tüm satırlarıyla), `CEK1` ve `CMK1`. Başka nesneye dokunmaz. Silmeden önce hedef sunucuyu ve veritabanını ekrana yazar. Kendi verin olan bir veritabanına karşı çalıştırmadan önce bağlantı dizesindeki `Database=` değerini kontrol et.
