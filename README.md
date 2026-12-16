# Madde Kullanımı Anketi ile Makine Öğrenmesi

Balıkesir Üniversitesi BMM4111 Makine Öğrenmesi dönem projesi. Aynı anket verisiyle üç problem incelendi: son ay içinde esrar kullanımı beyanını sınıflandırma, bir kişilik puanını tahmin etme ve benzer kişilik profillerini gruplama.

## Dosyalar

| Dosya | İçerik |
| --- | --- |
| [01_Veri_Hazirligi.ipynb](01_Veri_Hazirligi.ipynb) | CSV’yi okuma, veri kalitesi kontrolleri, hedefleri ve giriş özelliklerini hazırlama. |
| [02_Siniflandirma.ipynb](02_Siniflandirma.ipynb) | Çoğunluk sınıfı, lojistik regresyon ve iki yapay sinir ağı yapısını karşılaştırma. Test ölçütleri ve karışıklık matrisi. |
| [03_Regresyon.ipynb](03_Regresyon.ipynb) | Nscore puanı için ortalama tahmini, doğrusal regresyon ve rastgele orman. Hata ölçütleri ve gerçek-tahmin grafiği. |
| [04_Kumeleme.ipynb](04_Kumeleme.ipynb) | Altı kişilik puanı üzerinde K-Means, silhouette ile küme sayısı seçimi ve grup profilleri. |
| [drug_consumption.csv](drug_consumption.csv) | Dört defterin kullandığı 1.885 satırlık anket verisi. |

## Windows ve VS Code’da çalıştırma

Python 3.13 ve VS Code’un **Python** ile **Jupyter** eklentileriyle çalıştırıldı. Depoyu indirip proje klasöründe PowerShell açın.

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
~~~

VS Code’da proje klasörünü açın. Defterin sağ üst köşesindeki **Select Kernel → Python Environments** menüsünden **.venv** ortamını seçin ve **Run All** düğmesine basın. Defterler CSV’yi kendi başlarına okur. CSV dosyasını defterlerle aynı klasörde tutun. 'ModuleNotFoundError: sklearn' hatası alırsanız seçili Python ortamını kontrol edin.

## Deney düzeni ve sonuçlar

Sınıflandırma ve regresyonda aynı 1.508 eğitim ve 377 test kaydı kullanıldı. Model seçimi beş katlı çapraz doğrulamayla eğitim verisinde yapıldı. Kategori kodlama ve ölçekleme her katın eğitim parçasından öğrenildi. Kümeleme, hedef etiketleri olmadan altı kişilik puanıyla tüm kayıtları kullandı.

| Görev | Sonuç |
| --- | --- |
| Sınıflandırma | Lojistik regresyon testte %75,3 doğruluk ve 0,744 Macro F1 verdi. Çoğunluk sınıfı tahmininin doğruluğu %58,1 oldu. |
| Regresyon | Doğrusal regresyonun test RMSE’si 0,857, ortalama tahmininin test RMSE’si 1,029 oldu. |
| Kümeleme | İki küme 961 ve 924 katılımcı içerdi. 0,209 silhouette puanı, grupların zayıf ayrıştığını gösteriyor. |

Yanıtlar katılımcıların kendi beyanıdır. Sonuçlar bu anket örneklemi üzerinden yorumlandı.

## Veri kaynağı

Fehrman, E., Egan, V. ve Mirkes, E. (2015). *Drug Consumption (Quantified).* UCI Machine Learning Repository. [DOI: 10.24432/C5TC7S](https://doi.org/10.24432/C5TC7S). Veri lisansı [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Depodaki CSV, [sütun başlıkları eklenmiş veri kopyasına](https://github.com/deepak525/Drug-Consumption/blob/master/drug_consumption.csv) dayanır. Dosyanın karakter kodlaması ve satır sonları düzenlendi.
