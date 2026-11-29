# Ascii 3D Model Generator

Python ve PyQt5 kullanılarak geliştirilmiş, STL 3D modellerini gerçek zamanlı olarak ASCII karakterleriyle görüntüleyen masaüstü uygulaması.

Uygulama; STL dosyasının yüzey normallerini ışık yönüne göre hesaplar, modelleri X, Y ve Z eksenlerinde döndürebilir ve farklı yakınlaştırma oranlarında parazitsiz ASCII görünüm sunar.

## Özellikler

- `.stl` dosyalarını açma
- Ağaç yapılı STL yüzeylerini ASCII karakterleriyle işleme
- Açık-koyu parlaklık üzerinden gölgelendirme
- X, Y ve Z eksenlerinde sürgü ile döndürme
- `%1-%400` arasında yakınlaştırma
- Görüntüleme alanının boyutuna göre dinamik satır ve sütun hesabı
- Dosya menüsünden STL dosyası açma

## Gereksinimler

- Python 3
- NumPy
- NumPy-STL
- PyQt5

## Kurulum

1. Depoyu klonlayın:

```bash
git clone https://github.com/AktanGultekin/Ascii3DModelGenerator.git
cd Ascii3DModelGenerator
```

2. Sanal ortam oluşturup etkinleştirin:

```bash
python -m venv .venv
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

3. Gerekli paketleri yükleyin:

```bash
pip install numpy numpy-stl PyQt5
```

## Kullanım

Uygulamayı başlatın:

```bash
python main.py
```

1. **Load STL** butonuna veya **File → Open...** menüsüne tıklayın.
2. Ekranda ASCII görünümünü oluşturmak için bir `.stl` dosyası seçin.
3. **Rot X**, **Rot Y** ve **Rot Z** sürgülerini kullanarak modeli döndürün.
4. **Zoom** sürgüsüyle modeli büyültüp küçültün.

## Proje Yapısı

- `main.py` - PyQt5 masaüstü arayüzü, dosya seçimi ve uygulama döngüsü
- `functions.py` - Model dönüşümleri, ışıklandırma hesapları ve ASCII rasterleme
- `README.md` - Kurulum ve kullanım bilgileri
- `LICENSE` - MIT lisansı

## Nasıl Çalışır?

`numpy-stl` paketi STL dosyasını üçgen ağı olarak yükler. `functions.py` içindeki fonksiyonlar her üçgen köşesinin yüzey normalini ışık yönüyle karşılaştırarak parlaklık hesaplar. Model döndürülür, ölçeklenir ve ASCII görünüm alanına projekte edilir. Boş olmayan hücreler en parlak yüzeye ait karakterle doldurulur; parantez dışında kalan karakterler boşluk olarak gösterilir.

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında sunulmaktadır.
