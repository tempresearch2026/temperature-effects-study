
# Sıcaklık Kaynaklı Alan Kaymasının Lityum-İyon Pil SOH Tahmininde Nicel Analizi ve Transfer Öğrenme ile Azaltılması

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![XGBoost](https://img.shields.io/badge/XGBoost-1.7.6-orange.svg)](https://xgboost.readthedocs.io/)

Bu proje, lityum-iyon bataryalarda **25°C'den 4°C'ye sıcaklık düşüşünün** neden olduğu **alan kaymasını (domain shift)** nicel olarak analiz etmekte ve **beş farklı transfer öğrenme stratejisini** karşılaştırmaktadır.

## 📊 Temel Bulgular

| Metrik | Kaynak Alan (25°C) | Hedef Alan (4°C) - Doğrudan | Değişim |
|--------|-------------------|---------------------------|---------|
| **RMSE (%SOH)** | 1.25 | 4.02 | ▲ %221.7 |
| **MAE (%SOH)** | 0.75 | 3.53 | ▲ %373 |
| **R²** | 0.983 | 0.785 | ▼ %20.2 |

### Transfer Öğrenme Başarısı

| Strateji | RMSE (%SOH) | R² | Eğitim Süresi (sn) |
|----------|-------------|-----|-------------------|
| Doğrudan Uygulama (Base) | 4.0209 | 0.7845 | 0.001 |
| Belirsizlik Tabanlı (Ensemble) | **0.6450** | **0.9836** | 0.209 |
| Aşamalı Transfer | 0.6915 | 0.9785 | 0.114 |
| Seçici Transfer | 2.5539 | 0.8631 | 0.286 |

## 🚀 Başlangıç

### Gereksinimler

- Python 3.9 veya üzeri
- 8GB+ RAM (önerilen)

### Kurulum

```bash
# 1. Depoyu klonlayın
git clone https://github.com/your-username/battery-soh-transfer-learning.git
cd battery-soh-transfer-learning

# 2. Sanal ortam oluşturun (önerilen)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# veya
venv\Scripts\activate  # Windows

# 3. Gerekli kütüphaneleri yükleyin
pip install -r requirements.txt