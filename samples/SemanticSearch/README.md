# SemanticSearch (kitap Bölüm 11.4)

`dbo.Kb` bilgi tabanının ve sabit bir soru vektörünün (`dbo.KbQuery`) hazır verisi. Hazır veri
`examples/01-semantic-search-kb.sql` dosyasındadır ve bu klasördeki `make-kb.py` ile üretilir.

## Hazır veriyle çalıştırma (model gerekmez)

Depo kök dizininden, SQL Server 2025 kapsayıcısı çalışırken (kapsayıcı adı ve parola kök README'deki
hızlı başlangıçtaki gibi):

```bash
docker cp examples/01-semantic-search-kb.sql sqldev2025:/tmp/kb.sql
docker exec sqldev2025 /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P '<SA_PAROLASI>' -C -No -b -i /tmp/kb.sql
```

Betik `DevBook` yoksa oluşturur, `dbo.Kb` ve `dbo.KbQuery` tablolarını yeniden kurar ve
`dbo.usp_KbSearch` saklı yordamını oluşturur. Sonunda beklenen sonucu yazar: kimlikler `1, 3, 4`
ve uzaklıklar `0.4082, 0.7696, 0.8225`. Betik tekrar çalıştırılabilir.

## Kendi embedding'lerini üretme

Yerel bir Ollama gerekir (model `all-minilm`, 384 boyut):

```bash
ollama pull all-minilm
python3 samples/SemanticSearch/make-kb.py kb.sql query.txt
```

`make-kb.py`, `DOCS` ve `QUESTION` listesinden `kb.sql` ve `query.txt` üretir. Hazır veri bu betikle
üretildi, aynı model ve aynı metinlerle çalıştırınca depodakiyle birebir aynı dosyaları verdi. Başka bir
model kullanırsan vektör boyutu değişebilir, o zaman tablodaki `vector(384)` tanımını da değiştir.

## Bu veriyi kullananlar

- `samples/VectorSearchApi` (`/search` uç noktası, `sample-query.txt` soru vektörü)
- `samples/DataApiBuilder/dab-config-kb.json` (tablo okuması ve `KbSearch` saklı yordamı)
