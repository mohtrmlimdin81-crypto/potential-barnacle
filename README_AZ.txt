ARIA — ANDROID STUDIO LAYİHƏSİ

Bu, Android üçün başlanğıc Kotlin layihəsidir; hazır APK deyil.
İlkin imkanlar:
- Bənövşəyi söhbət interfeysi
- Android nitq tanıma pəncərəsi ilə mikrofon girişi
- Android TextToSpeech ilə səsli cavab (mövcud dil səslərindən asılıdır)
- Azərbaycan dili üçün ilkin seçim, ingilis/türk dili üçün sadə dil seçimi
- Sadə demo cavabları

MƏHDUDİYYƏTLƏR:
- Bu versiyada real süni intellekt modeli və server bağlantısı YOXDUR.
- Nitqin tanınması cihazdakı xidmətə əsaslanır və bəzi cihazlarda internet istəyə bilər.
- Azərbaycan dili üçün səsin mövcudluğu Android TTS mühərrikindən asılıdır; az-AZ dəstəklənməyə bilər.
- İnternetsiz işləyən nitq tanıma və TTS üçün uyğun dil paketləri/model ayrıca quraşdırılmalı və cihazda yoxlanmalıdır.
- Bu layihə kompilyasiya və real cihaz sınağından keçirilməyib.

AÇMAQ:
1. Kompüterdə Android Studio quraşdır.
2. Bu qovluğu Android Studio ilə aç.
3. Gradle sync et, Android SDK 35 yüklə.
4. Planşeti USB debugging ilə qoş və Run et.
5. APK yaratmaq üçün Build > Build APK(s).

NÖVBƏTİ MƏRHƏLƏ:
Real AI üçün backend və model seçilməlidir. API açarını Android tətbiqinə birbaşa yerləşdirmək təhlükəsiz deyil.
