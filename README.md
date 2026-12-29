# AdentA — stomatologiya saytı

Bu paket Vercel və ya GitHub Pages kimi statik hosting xidmətlərində yayımlana bilən sayt fayllarını ehtiva edir.

## Fayllar
- `index.html` — saytın bütün HTML, CSS və JavaScript kodu.
- Şəkillər Unsplash üzərindən yüklənir; şəkillərin görünməsi üçün internet bağlantısı lazımdır.

## Vercel-də yayımlamaq
1. ZIP-i çıxarın.
2. `index.html` və `README.md` fayllarını GitHub repozitoriyasının əsas qovluğuna yükləyin.
3. Dəyişiklikləri commit edin.
4. Vercel-də həmin GitHub repozitoriyasına bağlı layihəni açın və deployment tamamlanmasını gözləyin.

## Firebase Authentication
Saytda təqdim edilən Firebase layihə konfiqurasiyası istifadə olunur:
- Project ID: `adenat-21631`
- Authentication → Sign-in method bölməsində Email/Password və Google aktiv olmalıdır.
- Authentication → Settings → Authorized domains bölməsinə `denta-iunm.vercel.app` əlavə edilməlidir.
- Google girişində Firebase layihəsinin OAuth/Google parametrlərini yoxlayın.

## Vacib qeydlər
- E-poçt formu mövcud Firebase Authentication üzərindən giriş və qeydiyyat etməyə çalışır.
- Qəbul formu WhatsApp mesajını hazırlayır; istifadəçi WhatsApp-da mesajı özü göndərir.
- Pasiyent rəyləri üçün bu versiyada ortaq verilənlər bazası yoxdur. Rəylər funksiyası ictimai paylaşım kimi təqdim edilmir.
- İş saatı barədə yalnız məlum olan başlanğıc vaxtı (10:00) göstərilir; bağlanış vaxtı uydurulmayıb.
- Həkimin şəxsi fotosu və QR kodu əlavə edilməyib.
- Xidmət kartları nümunə xarakterlidir; saytı yayımlamazdan əvvəl klinika ilə dəqiqləşdirin.
- Firebase Web API açarı brauzer tərəfində görünür; Firebase API key məhdudiyyətlərini və təhlükəsizlik parametrlərini düzgün qurun.
