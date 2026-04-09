
# Gemini API Python Demo

Bu proje, Google Gemini API kullanarak Python ile basit bir içerik üretme örneğidir.

**Özellikler**
- Gemini 2.5 Flash modeli kullanımı
- Python ile API entegrasyonu
- Basit hata yönetimi

**Ortam Değişkenleri**
Proje çalıştırmadan önce .env dosyası oluştur:
GOOGLE_API_KEY=your_api_key_here

**Örnek Çıktı**
Yazılımcı neden kahve içer?
Çünkü bug'larla baş edebilmek için Java'ya ihtiyacı var ☕

Bu projede Google Gemini ailesine ait Gemini 2.5 Flash modeli tercih edilmiştir.
Gemini ekosisteminde farklı ihtiyaçlara yönelik çeşitli modeller bulunmaktadır. 
Örneğin:
Daha yüksek doğruluk ve karmaşık görevler için daha güçlü modeller
Daha hızlı ve düşük maliyetli kullanım için optimize edilmiş modeller

Bu projede Gemini 2.5 Flash seçilmesinin nedeni:

⚡ Hızlı yanıt süresi
💰 Düşük maliyetli kullanım
🧪 Basit ve küçük ölçekli denemeler için yeterli performans

Her ne kadar diğer Gemini modelleri de kullanılabilir olsa da, proje ihtiyaçlarına en uygun modeli seçmek performans ve verimlilik açısından önemlidir.
Bu nedenle bu örnekte, hızlı prototipleme ve öğrenme sürecine uygun bir model tercih edilmiştir.

<img width="1207" height="86" alt="Ek Açıklama 2026-04-09 160225" src="https://github.com/user-attachments/assets/5a03eba6-429b-4842-83b3-b15e93ce066d" />

**Sanal Ortam (Virtual Environment) Oluşturma**

Projede bağımlılıkları izole etmek için bir sanal ortam (venv) oluşturulmuştur.

Visual Studio Code üzerinden Command Palette kullanılarak kolayca oluşturabilirsiniz:
1.Command Palette
2.Python: Create Environment
3.Ortam türü olarak seç:
Venv
4.Python versiyonunu seç

**Ortamı Aktifleştirme**
Windows:

venv\Scripts\activate

Mac / Linux:

source venv/bin/activate

**Bağımlılıkları Yükleme**
pip freeze requirements.txt

**Not**

API anahtarınızı asla herkese açık paylaşmayın.
