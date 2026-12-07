# Lace Pavilion VR

Lace Wall araştırmasındaki yürünebilir pavyon simülasyonu, Meta Quest 3 (WebXR) için.

## GitHub Pages ile yayınlama (HTTPS)
1. GitHub'da yeni bir repo oluştur (ör. `lace-pavilion-vr`).
2. Bu klasördeki dosyaları (`index.html`, `README.md`, `.nojekyll`) repo köküne yükle.
3. Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save.
4. Bir dakika sonra `https://<kullanici>.github.io/lace-pavilion-vr/` adresi hazır olur.

## Quest 3'te kullanım
1. Quest Browser'da bu adresi aç.
2. **Quest 3 VR'a gir** düğmesine bas.
3. Sol çubuk: yürü · Sağ çubuk: 30° dön · Baş: bak.
4. VR görünümündeki **VR'dan çık** düğmesini kullan. Tarayıcı DOM overlay'i desteklemiyorsa Quest menüsünden VR oturumunu bitir.

## Masaüstü
Sayfada "Walk inside (FPS)": WASD yürü, Shift koş, fare ile bak. Ekranda kalan çıkış düğmesi veya Esc ile çık.

## Notlar
- Başlangıç görünümü gündüz; gece parıltısı isteğe bağlıdır.
- Quest'te her göz için çizim çözünürlüğü küçültüldü (göz genişliğinin %42'si, en çok 800 piksel). Dokular kare başına yeniden ayrılmadan güncellenir.
- Yerelde test: `python -m http.server`, ardından `adb reverse tcp:8000 tcp:8000` ve Quest'te `localhost:8000`.
