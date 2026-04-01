# HaxBall Brute Force Login Script

HaxBall odasına `!giris <parola>` komutuyla sözlük saldırısı yapan Python scripti.

> **Sorumluluk Reddi (Disclaimer):**
> Bu araç yalnızca eğitim ve araştırma amaçlıdır. Sadece kendi oluşturduğunuz veya izin aldığınız odalarda kullanın. Başkalarının hesaplarına veya odalarına yetkisiz erişim girişimi yasa dışıdır. Aracın kötüye kullanımından doğacak her türlü sorumluluk kullanıcıya aittir.

## Gereksinimler

- **Python 3.8+**
- **Google Chrome** tarayıcısı (güncel sürüm)

## Kurulum

```bash
pip install -r requirements.txt
```

## Wordlist (Parola Listesi)

Proje klasörüne `wordlist.txt` adında bir dosya koyun. Her satırda bir parola olmalı:

```
123456
password
admin
haxball
```

### RockYou Sözlüğü

RockYou (~14 milyon parola) indirmek için:
- https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt

İndirdikten sonra proje klasörüne koyun ve scripti çalıştırırken parametre olarak verin:

```bash
python haxball_brute.py rockyou.txt
```

## Çalıştırma

```bash
# Varsayılan wordlist.txt ile
python haxball_brute.py

# Farklı wordlist + özel bekleme süresi (saniye)
python haxball_brute.py rockyou.txt 3.0
```

## Script Akışı

1. Chrome tarayıcısı açılır ve HaxBall odasına gidilir
2. Siz odaya girip oyuna katılırsınız
3. Terminalde ENTER'a basarsınız
4. Script sırayla her parolayı `!giris <parola>` olarak chat'e yazar
5. Denenen parolalar `denenen_parolalar.log` dosyasına kaydedilir
6. Script tekrar çalıştırıldığında daha önce denenen parolalar atlanır
