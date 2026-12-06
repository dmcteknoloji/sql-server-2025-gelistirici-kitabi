# VectorSearchApi (.NET 10 minimal API)

SQL Server 2025 vektör aramasını bir REST endpoint'ine bağlayan **derlenip çalışan** örnek
(kitap Bölüm 8, "Koddan Bağlanma"). `dotnet build` ile hatasız derlenir.

## Önkoşul: dbo.Kb tablosu

`/search`, `dbo.Kb(id, chunk, embedding vector(384))` tablosunu sorgular. Kök README'deki hızlı
başlangıçtan sonra, depo kök dizininden hazır veriyi yükle (model ya da dış servis gerekmez):

```bash
docker cp examples/01-semantic-search-kb.sql sqldev2025:/tmp/kb.sql
docker exec sqldev2025 /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P '<SA_PAROLASI>' -C -No -b -i /tmp/kb.sql
```

## Çalıştırma

Yine depo kök dizininden. API ana makinede çalıştığı için konteynerin portu yayınlanmış olmalı. Kök
README'deki hızlı başlangıcın 5. adımına göre konteyneri `-p 14330:1433` ile başlat. `<SA_PAROLASI>`
yerine kendi parolanı yaz:

```bash
export SQL_CONN="Server=localhost,14330;Database=DevBook;User Id=sa;Password=<SA_PAROLASI>;Encrypt=True;TrustServerCertificate=True"
dotnet run --project samples/VectorSearchApi --urls http://localhost:5080
```

Başka bir terminalde, hazır soru vektörüyle (`sample-query.txt`, virgülle ayrılmış 384 sayı) arama yap:

```bash
curl -s "http://localhost:5080/search?q=$(cat samples/VectorSearchApi/sample-query.txt)"
```

Beklenen yanıt HTTP 200 ve şu üç kayıt (en yakın `id` 1):

```json
[{"id":1,"chunk":"SQL Server 2025 offers a built-in vector type and DiskANN index for semantic similarity search.","dist":0.4082},{"id":3,"chunk":"The native JSON type stores documents in a binary format and speeds up indexed queries.","dist":0.7696},{"id":4,"chunk":"Regular expression functions provide pattern matching and validation without CLR.","dist":0.8225}]
```

`dbo.Kb` yoksa `/search` HTTP 500 döner ve günlükte `Invalid object name 'dbo.Kb'` görünür.

Vektör, taşınabilirlik için JSON dizisi metni olarak gönderilip motorda `CAST(... AS vector(384))`
ile dönüştürülür. `Microsoft.Data.SqlClient` 6.1+ ile native `SqlVector<float>` + `SqlDbType.Vector`
de kullanılabilir (Program.cs içindeki nota bakın).
