# Gemstone O1 Montaj Hatası Tespiti

T3 Gemstone Challenge için kamera tabanlı görsel denetim üzerine devam eden çalışma. İlk prototip, YOLO11 ile görüntülerdeki vidaları tespit eder.

- `YOLO_Vida_Egitimi.ipynb`: Colab üzerinde eğitim, test ve örnek tahmin akışı.
- `test_olcumleri.json`: Önceki 300 sentetik görüntülük deneyin ayrı test kümesi sonuçları.
- `ornek_cikti.json`: Bir tahminin kutu ve güven skoru çıktısı.

Eğitimi tekrar çalıştırmak için defterin beklediği YOLO biçimindeki `vida_yolo_veri.zip` eğitim arşivini Colab'a yükleyin. Veri arşivi ve model ağırlıkları bu depoda bulunmuyor. Sentetik verideki sonuçlar gerçek montaj koşullarındaki doğruluğu veya Gemstone O1 üzerinde çalışma performansını göstermez. Gerçek görüntülerle ve kart üzerinde doğrulama devam eden çalışmanın kapsamındadır.
