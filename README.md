# Kalp Hastalığı Risk Tahmini

Klinik verilerden kalp hastalığı riskini tahmin eden makine öğrenmesi projesi. Dört sınıflandırma modeli karşılaştırılır, seçilen model Streamlit arayüzüyle kullanılır.

> Eğitim amaçlıdır. Tıbbi teşhis veya doktor tavsiyesi yerine geçmez.

## Sonuçlar

Tekrarlar temizlendikten sonra 302 kayıt kaldı, 61 kayıt test için ayrıldı.

| Model | Çapraz doğrulama | Test doğruluğu | Test F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | 0,838 | 0,803 | 0,824 | 0,871 |
| Random Forest | 0,842 | 0,770 | 0,788 | 0,874 |
| Gradient Boosting | 0,826 | 0,721 | 0,746 | 0,826 |
| **SVM (seçilen)** | **0,850** | 0,770 | 0,794 | 0,842 |

SVM en yüksek çapraz doğrulama ortalamasına göre seçildi. Test kümesinde Logistic Regression daha yüksek doğruluk verdi. Test kümesi küçük olduğu için farklar temkinli yorumlanmalı.

## Dosyalar

`kalp hastalığı proje/` klasöründe:

- `kalp_hastaligi_risk_tahmin_projesi.zip`: kodlar, eğitilmiş model ve raporlar
- `archive.zip`: ham veri seti (`heart.csv`)
- `Ilhan_Yigit_Kocadere_Kalp_Hastaligi_Risk_Tahmin_Poster_50x70.pdf`: akademik poster

## Çalıştırma

Proje zip'ini çıkar, klasörde terminal aç:

```bash
pip install -r requirements.txt
python 03_veri_temizle.py
python 04_model_egit.py
streamlit run app.py
```

## Teknolojiler

Python, pandas, NumPy, scikit-learn, Matplotlib, Streamlit

## Geliştirici

İlhan Yiğit Kocadere, Kapadokya Üniversitesi, Yönetim Bilişim Sistemleri
