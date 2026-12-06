# Baskıların üretimi / How the editions are built

Bu sayfa PDF ve DOCX dosyalarının kaynaklardan nasıl üretildiğini anlatır. EPUB ve `docs/*.html` için üretim adımı belgelenemedi, nedeni aşağıda yazıyor.
This page explains how the PDF and DOCX files are produced from the sources. The production steps for EPUB and `docs/*.html` could not be documented, the reason is written below.

## Durum özeti

| Baskı | Üretim adımı belgeli mi | Not |
| --- | --- | --- |
| PDF (`pdf/`) | Evet | Aşağıda adımlar var. Derleme hattı depoda değil. |
| DOCX (`docx/`) | Evet | PDF ile aynı komutla üretiliyor. İçeriği elle doğrulanmadı. |
| EPUB (`epub/`) | Hayır | Üretim betiği ya da komutu bulunamadı. Dosyanın `nav.xhtml` içinde `pandoc` izi var, bu yüzden pandoc ile üretildiği tahmin ediliyor, ama komut ve ayarlar bilinmiyor. |
| Web baskısı (`docs/tr.html`, `docs/en.html`) | Hayır | Üretim betiği bulunamadı. Yapıları PDF için kullanılan HTML dönüştürücünün eski bir sürümüne benziyor, ama bu doğrulanmadı. |

Derleme hattı bilerek bu depoda tutulmuyor, depo sahibinin kendi bilgisayarında duruyor. Bu yüzden aşağıdaki komutları yalnızca hat kurulu olan makinede çalıştırabilirsiniz. Bir bölümü düzeltip baskıları yenilemek isteyen katkıcı, kaynak Markdown'ı düzeltmeli ve baskıların yenilenmesini PR'da not etmelidir.

## Kaynaklar

- Metin: `tr/README.md` ve `en/README.md`. Baskılar bunlardan üretilir, tek gerçek kaynak bunlardır.
- Görseller: Türkçe baskı `assets/fig-*.png`, İngilizce baskı `assets/en/fig-*.png` dosyalarını kullanır. Sekiz şemanın SVG kaynağı iki dosyada tutulur, Türkçe ve İngilizce etiketli olarak, bunlar da hatla birlikte depo dışındadır.
- Kod örnekleri (`examples/`, `samples/`) baskıya girmez, ayrı olarak CI ile doğrulanır.

## Araçlar ve sürümler

Aşağıdaki sürümlerle çalıştırıldı ve ölçüldü (macOS).

| Araç | Sürüm | Ne için |
| --- | --- | --- |
| Python | 3.14.5 | HTML dönüştürücü, PDF sonlandırıcı, DOCX üretici |
| pypdf, pikepdf | 6.14.2, 10.10.0 | PDF yer imi, üst veri ve bağlantı denetimi |
| python-docx | sürümü kaydedilmedi | DOCX üretimi |
| Node | 22.20.0 | PDF ve diyagram üretimi |
| puppeteer-core | 23.11.1 | Chrome'u komutla sürmek |
| Google Chrome | 158.0.8127.108 | HTML'den PDF, SVG'den PNG |
| pdftotext (poppler) | sürümü kaydedilmedi | Doğrulama ölçümleri |

## PDF ve DOCX üretimi

Hattın `rebuild-book.sh` betiği iki dil için sırayla şunları yapar:

1. Markdown'dan baskıya hazır HTML üretir (`build_html.py`). İlk geçişte tıklanır içindekiler için yer tutucu sayfa numaraları yazılır.
2. Chrome ile bu HTML'i PDF'e basar (`printpdf.mjs`, puppeteer).
3. Chrome'un içindekilerdeki bağlantılar için kaydettiği hedef sayfaları okur (`pages_of.py`). HTML gerçek sayfa numaralarıyla ikinci kez üretilir ve yeniden PDF'e basılır.
4. PDF'e yazar üst verisini ve başlıklardan yer imlerini ekler (`pdf_finalize.py`).
5. PDF'i doğrular (`verify_pdf.py`): içindekilerdeki her bağlantının hedefi basılı sayfa numarasıyla aynı mı, tek başına duran `>` satırı var mı, dış bağlantıların sayısı.
6. İsteğe bağlı olarak DOCX üretir (`build_docx.py`).

Komut (depo kökü `REPO` ile verilir, `BUILD_DOCX=0` DOCX üretimini kapatır):

```bash
REPO=/yol/sql-server-2025-gelistirici-kitabi bash rebuild-book.sh
```

Beklenen çıktılar:

- `pdf/SQL-Server-2025-Gelistirici-Kitabi-TR.pdf` ve `pdf/SQL-Server-2025-Developer-Handbook-EN.pdf`
- `docx/SQL-Server-2025-Gelistirici-Kitabi-TR.docx` ve `docx/SQL-Server-2025-Developer-Handbook-EN.docx`

Betik her dil için sayfa sayısını ve boş sayfaları yazdırır. Çıktıda `uyusmayan 0` ve `tek '>' satiri: 0` görünmelidir.

Diyagramları değiştirirseniz PNG'leri ayrıca üretin: `node render_diagrams.mjs diagrams.html <klasör>` (Türkçe) ve `diagrams-en.html` (İngilizce). Çıkan `fig-*.png` dosyalarını Türkçe için `assets/` altına, İngilizce için `assets/en/` altına koyun.

## Bu belgelenen akışın nasıl doğrulandığı

Hat, depodan temiz bir çalışma klasörüne alınan `main` üzerinde çalıştırıldı. Metin, iki dilin PDF'lerine yansıdı ve DOCX dosyaları üretildi. Türkçe diyagramlar depodakiyle piksel düzeyinde aynı çıktı. Ölçümler (sayfa sayısı, kısa sayfa, iç ve dış bağlantı, yer imi) ilgili PR'da tablo halinde.

Doğrulanmayanlar: araçların sıfırdan kurulduğu temiz bir makinede çalıştırma, Windows ve Linux, DOCX içeriğinin Word'de elle kontrolü.

## Hangi dosyalar aynı katkıda gider

- Metin düzeltmesi: `tr/README.md` ve `en/README.md` birlikte.
- Baskı dosyaları (`pdf/`, `docx/`, `docs/*.html`, `epub/`): ayrı bir "baskıları yenile" katkısında, metin düzeltmelerinden sonra. İkili dosyalar satır satır incelenemediği için metin düzeltmesiyle karıştırılmaz.

---

## English summary

The PDF and DOCX files are built from `tr/README.md` and `en/README.md` by a private build pipeline that is intentionally not in this repository. The pipeline converts Markdown to print HTML, prints it to PDF with headless Chrome (puppeteer), builds a clickable table of contents in two passes, adds bookmarks and metadata, verifies the links, and optionally builds DOCX. Versions it was run with: Python 3.14.5, pypdf 6.14.2, pikepdf 10.10.0, Node 22.20.0, puppeteer-core 23.11.1, Google Chrome 158.0.8127.108. English diagrams live in `assets/en/`.

The production steps for the EPUB files and for `docs/tr.html` and `docs/en.html` could not be found anywhere and are therefore not documented. The EPUB files contain a `pandoc` trace in `nav.xhtml`, but the command and options are unknown. Contributors should fix the source Markdown and note in the PR that the editions need regenerating. Edition files go in a separate contribution after text fixes.
