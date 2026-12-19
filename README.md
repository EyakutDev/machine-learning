# Madde Kullanımı Anketi ile Makine Öğrenmesi

Balıkesir Üniversitesi BMM4111 Makine Öğrenmesi dönem projesi

Bu çalışmada aynı anket verisinden üç farklı soru çıkardık. Katılımcının son bir ayda esrar kullandığını beyan edip etmediğini **sınıflandırdık**, `Nscore` kişilik puanını **tahmin ettik** ve benzer kişilik puanlarına sahip katılımcıları **grupladık**. Amacımız, her soruya uygun yöntem seçmek ve elde ettiğimiz sonucu nasıl değerlendireceğimizi göstermekti.

![1.885 katılımcının sınıf dağılımı, eğitim ve test bölmesi ve üç öğrenme görevinin özeti](docs/figures/01-veri-ve-deney.png)

Dört tam sayfalık grafik ve tabloyu [sonuç galerisi](docs/sonuc-sayfalari/README.md) üzerinden inceleyebilirsiniz.

## Veri kümesi

[UCI Drug Consumption (Quantified)](https://doi.org/10.24432/C5TC7S) veri kümesinde **1.885 katılımcı ve 32 sütun** var. Her satır bir kişinin anket yanıtlarını içeriyor. Yaş grubu, cinsiyet, eğitim, ülke ve etnik köken sayılarla kodlanmış kategoriler. Kişilik puanları ise sayısal değişkenler.

Veriyi incelerken eksik hücreye veya tekrarlanan kayda rastlamadık. Sınıflandırma ve regresyonda beş demografik değişkeni ve altı kişilik puanını kullandık. Kayıt numarası, madde kullanımı yanıtları ve regresyon hedefi olan `Nscore` model girdilerine alınmadı. Kümelemede yalnızca altı kişilik puanını kullandık.

## Üç görev ve sonuçları

### 1. Sınıflandırma · Son bir ayda esrar kullanımı beyanı

`Cannabis` sütunundaki son ay, son hafta veya son gün yanıtlarını (`CL4–CL6`) **sınıf 1** olarak kodladık. Diğer yanıtlar (`CL0–CL3`) **sınıf 0** oldu. Veri kümesinde sınıf 1’de 788, sınıf 0’da 1.097 kişi var. Sınıf 0, daha önce kullanım bildiren katılımcıları da içeriyor.

Herkese eğitimdeki çoğunluk sınıfını veren başlangıç modelini, lojistik regresyonu ve iki yapay sinir ağı mimarisini (16 ve 32–16 gizli katman boyutları) karşılaştırdık. Model seçiminde **Macro F1** kullandık. Bu ölçüt iki sınıfın F1 puanına eşit ağırlık verir.

| Model | CV Macro F1 | Test Macro F1 | Test doğruluğu |
| --- | ---: | ---: | ---: |
| Çoğunluk sınıfı (baseline) | 0,368 | 0,367 | %58,1 |
| **Lojistik regresyon** | **0,790** | **0,744** | **%75,3** |
| Yapay sinir ağı (32, 16) | 0,771 | 0,743 | %75,1 |

Yapay sinir ağlarının çapraz doğrulama puanları 0,766 ve 0,771 oldu. Tablodaki 32–16 mimarisi, iki ağ arasından çapraz doğrulamayla seçildi. Lojistik regresyon 377 test kaydının 284’ünü doğru sınıflandırdı. Karışıklık matrisi, son bir ayda kullanım bildiren 158 kişinin 52’sini kaçırdığını gösteriyor.

![Dört sınıflandırma yaklaşımının çapraz doğrulama Macro F1 puanları ve lojistik regresyonun test karışıklık matrisi](docs/figures/02-siniflandirma.png)

### 2. Regresyon · Nscore kişilik puanı tahmini

`Nscore` anketten elde edilen sayısal bir kişilik puanı. Eğitimdeki ortalama puanı herkese veren başlangıç modelini, doğrusal regresyonu ve rastgele ormanı (Random Forest) karşılaştırdık. Modeli, çapraz doğrulamada en düşük **RMSE** değerine göre seçtik. RMSE hedef puanla aynı birimdedir ve büyük hatalara daha fazla ağırlık verir.

| Model | CV RMSE | Eğitim RMSE | Test RMSE | Test R² |
| --- | ---: | ---: | ---: | ---: |
| Ortalama tahmini (baseline) | 0,990 | 0,990 | 1,029 | −0,012 |
| **Doğrusal regresyon** | **0,825** | 0,801 | **0,857** | **0,298** |
| Rastgele orman | 0,854 | 0,605 | 0,863 | 0,289 |

Rastgele ormanda eğitim ve test hatası arasındaki fark daha büyüktü. Testte en düşük hata doğrusal regresyonda çıktı. Regresyon defterinde ayrıca MAE ve MSE değerleri ile gerçek ve tahmin edilen puanların grafiği yer alıyor.

![Regresyon modellerinin eğitim ve test RMSE karşılaştırması ile doğrusal regresyonun gerçek ve tahmin edilen Nscore değerleri](docs/figures/03-regresyon.png)

### 3. Kümeleme · Kişilik puanlarına göre gruplama

Dışadönüklük, açıklık, uyumluluk, sorumluluk, dürtüsellik ve heyecan arayışı puanlarını standartlaştırdık. Ardından K-Means ile **2–8 küme** denedik. Silhouette puanı, gözlemlerin kendi kümelerine yakınlığını ve diğer kümelerden ne kadar ayrıldığını özetler.

En yüksek silhouette puanı **iki kümede 0,209** oldu. 961 kişilik kümede ortalama sorumluluk ve uyumluluk, 924 kişilik kümede ise ortalama dürtüsellik ve heyecan arayışı daha yüksekti. Silhouette puanı düşük olduğu için bu grupları anket örneklemindeki ortalama farkları özetlemek için kullandık.

![2–8 küme için silhouette puanları ve seçilen iki kümenin ortalama kişilik puanları](docs/figures/04-kumeleme.png)

## Model seçimi ve veri sızıntısı

- **Aynı eğitim ve test bölmesi.** Sınıflandırma ve regresyonda 1.508 eğitim, 377 test kaydı kullandık. Bölmede kullanım sınıflarının oranını koruduk ve rastgelelik tohumunu `42` olarak sabitledik.
- **Eğitim verisinde beş katlı çapraz doğrulama (CV).** Her turda dört parçayla modeli eğittik, bir parçayla ölçtük ve beş ölçümün ortalamasını aldık. Kategori kodlama ve ölçekleme de her turun eğitim parçasından öğrenildi. Ayrı test kümesi son değerlendirme için kullanıldı.
- **Model girdileri.** `Cannabis` sınıflandırma hedefini ürettiği için girdilerden çıkarıldı. Regresyon defterinde bu sütun aynı eğitim ve test bölmesini oluşturmak için kullanıldı. Kümelemede hedef etiketleri olmadan bütün örneklem incelendi.

Yanıtlar katılımcıların kendi beyanına dayanıyor. Bulgular bu anket örneklemi üzerinden yorumlandı.

## Defterler ve çalıştırma

| Dosya | İçerik |
| --- | --- |
| [01 · Veri Hazırlığı](01_Veri_Hazirligi.ipynb) | Veri kalitesi kontrolleri, sınıf dağılımı ve kullanılan sütunlar |
| [02 · Sınıflandırma](02_Siniflandirma.ipynb) | Model karşılaştırması, test ölçütleri ve karışıklık matrisi |
| [03 · Regresyon](03_Regresyon.ipynb) | Eğitim ve test hataları, gerçek ve tahmin edilen puanların grafiği |
| [04 · Kümeleme](04_Kumeleme.ipynb) | Silhouette grafiği ve kümelerin ortalama kişilik puanları |
| [Veri dosyası](drug_consumption.csv) | Dört defterin okuduğu CSV |
| [Python bağımlılıkları](requirements.txt) | Deneylerde kullanılan paket sürümleri |

Windows’ta Python 3.13 ve VS Code’un **Python** ile **Jupyter** eklentileri kullanıldı. Depoyu indirip proje klasöründe PowerShell açın ve şu iki komutu çalıştırın.

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
~~~

VS Code’da bu klasörü açın. Her defterde **Select Kernel → Python Environments** menüsünden `.venv` ortamını seçip **Run All** düğmesine basın. Defterler birbirinden bağımsız çalışır ve her biri CSV’yi bulunduğu klasörden okur. Çalışmayı baştan incelemek için 01’den 04’e doğru ilerleyin.

## Veri kaynağı ve lisans

Fehrman, E., Egan, V. ve Mirkes, E. (2015). *Drug Consumption (Quantified).* UCI Machine Learning Repository. [DOI 10.24432/C5TC7S](https://doi.org/10.24432/C5TC7S) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Depodaki CSV, [sütun başlıkları eklenmiş veri kopyasına](https://github.com/deepak525/Drug-Consumption/blob/master/drug_consumption.csv) dayanır. Dosyanın karakter kodlaması ve satır sonları düzenlendi.
