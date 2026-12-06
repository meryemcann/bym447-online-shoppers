# Online Alışveriş Oturumlarında Satın Alma Niyetinin Tahmini

**BYM447 Makine Öğrenmesi — Dönem Projesi (2026-2027 Güz)**
İstanbul Sağlık ve Teknoloji Üniversitesi, Yazılım Mühendisliği Bölümü

**Hazırlayan:** Meryem Can (230609010)
**Dersin eğitmeni:** Dr. Öğr. Üyesi Cem Bulut

## Proje

Bir e-ticaret oturumunun satın almayla bitip bitmeyeceğini (`Revenue`) oturumdaki gezinme davranışından tahmin eden ikili sınıflandırma çalışması. Veri hazırlıktan değerlendirmeye kadar tüm süreç tek bir notebook'ta yer alır:

- ham verinin en başta eğitim/test olarak ayrılması; keşifsel veri analizi ve tüm kararların yalnızca eğitim kümesine dayanması,
- sızıntıyı önleyen `Pipeline` tabanlı ön işleme (özellik mühendisliği, aykırı değer kırpma + log, ölçekleme, nadir kategori birleştirme, one-hot kodlama, sınıf ağırlıklandırma),
- referans modeller ve altı yöntemin (Lojistik Regresyon, k-NN, Karar Ağacı, Rastgele Orman, Gradyan Artırma, SVM) 5 katlı CV ile karşılaştırılması,
- test kümesinde tek seferlik değerlendirme,
- ablasyon çalışması, öğrenme ve doğrulama eğrileri, hata analizi,
- işe yaramayan yaklaşımların (SMOTE, MLP, etkileşim terimleri, eşik ayarı) denenmesi.

## Veri seti

**Online Shoppers Purchasing Intention Dataset** — UCI Machine Learning Repository (CC BY 4.0)
https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset
DOI: [10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q)

Veri dosyası bu repoda **yoktur**. Notebook, ilk hücrede veriyi UCI'nin resmi bağlantısından indirir:
`https://archive.ics.uci.edu/static/public/468/online+shoppers+purchasing+intention+dataset.zip`

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook 230609010_MeryemCan_BYM447.ipynb
```

Notebook'u baştan sona sırayla çalıştırın (Run All). Rastgelelik `random_state=42` ile sabitlenmiştir; sonuçlar her çalıştırmada aynıdır. İki çekirdekli bir bilgisayarda tam çalıştırma yaklaşık 10 dakika sürer. Notebook çalışırken şekilleri `figures/`, tabloları ve özet sayıları `outputs/` klasörüne yazar.

## Ana sonuçlar (test kümesi)

| Model | F1 | Precision | Recall | PR-AUC | ROC-AUC |
|---|---|---|---|---|---|
| Rastgele Orman (eşik 0,57) | 0,667 | 0,630 | 0,709 | 0,733 | 0,926 |
| Kural: `PageValues > 0` | 0,649 | 0,555 | 0,780 | – | – |

Ayrıntılı yorumlar, ablasyon ve hata analizi sonuçları proje raporundadır.

## Yapay zekâ kullanımı

Bu projede kod ve rapor taslağının hazırlanmasında Anthropic'in Claude yapay zekâ asistanı kullanılmıştır; kullanımın adım adım dökümü raporun 11. bölümündedir.

## Kaynak

Sakar, C. O., Polat, S. O., Katircioglu, M., & Kastro, Y. (2019). Real-time prediction of online shoppers' purchasing intention using multilayer perceptron and LSTM recurrent neural networks. *Neural Computing and Applications, 31*(10), 6893–6908. https://doi.org/10.1007/s00521-018-3523-0
