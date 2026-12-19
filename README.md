# Gerçek Zamanlı Duruş Bozukluğu Tespit Sistemi

**Ders:** Dijital Görüntü Çözümleme (Final Projesi)  
**Üniversite / Bölüm:** Mehmet Akif Ersoy Üniversitesi — Bilişim Sistemleri ve Teknolojileri  
**Sınıf:** BST 4/A  
**Öğrenci:** Kayra Can Erese  
**Öğrenci No:** 2312506030  
**Teslim Tarihi:** 22 Aralık 2026  

---

## Projenin Amacı
Bilgisayar başında uzun süre çalışan öğrencilerin ve masa başı çalışanlarının(yazılımcı vb.) yaşadığı öne eğilme/kamburlaşma sorununu webcam üzerinden gerçek zamanlı tespit etmek ve kişi 5 saniye boyunca hatalı duruşta kaldığında görsel ve sesli uyarı vermektir.

## Proje Dosyaları ve 3 Aşamalı Geliştirme Süreci

* **`1_veri_toplama.ipynb` (1. Aşama):** OpenCV ve MediaPipe ile kameradan kafa (burun, kulaklar) ve omuz eklem noktalarını çıkarır, verileri omuz genişliğine göre normalize edip CSV dosyasına kaydeder.
* **`durus_verisi.csv` (1. Aşama):** Toplanan veri seti (toplam 274 satır: 144 dik, 130 kambur).
* **`2_model_egitimi.ipynb` (2. Aşama):** `durus_verisi.csv` verisiyle Logistic Regression ve Random Forest modellerini eğitip karşılaştırır ve en iyi modeli kaydeder.
* **`durus_modeli.pkl` (2. Aşama):** Eğitilmiş `StandardScaler + LogisticRegression` modeli.
* **`3_gercek_zamanli_tespit.ipynb` (3. Gün):** Eğitilen modeli canlı kamerada çalıştırır, 5 saniye kambur durulunca kırmızı çerçeve ve sesli uyarı verir; çıkışta toplam süreleri yazdırır.

## Nasıl Çalışır?
1. Sabit piksel eşikleri boy ve kamera mesafesine göre bozulacağı için burun, kulak ve omuz koordinatları **iki omuz arası mesafeye bölünerek** normalize edilmiştir.
2. `%80 eğitim / %20 test` ayrımında Logistic Regression ve Random Forest modellerinin ikisi de test setinde `%100` doğruluk verdiği için `durus_modeli.pkl` olarak Logistic Regression kaydedilmiştir. *(Veri tek kişiyle toplandığı için test ayrışması yüksek çıkmıştır; farklı kişilerden veri eklendikçe genelleme artacaktır.)*
3. Canlı testlerde sadece kafayı eğince yanlış uyarı vermemesi için karar eşiği `%50` yerine **`%55`** olarak ayarlanmıştır.

## Kurulum ve Çalıştırma
Windows'ta Python 3.10 ile test edilmiştir. Gerekli kütüphaneler:

```bash
pip install opencv-python mediapipe==0.10.21 scikit-learn pandas numpy joblib ipykernel
