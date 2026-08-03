# MedicalCheckIn Releases

Публічний binary-only репозиторій для встановлення та автоматичної перевірки оновлень MedicalCheckIn.

Вихідний код застосунку тут не публікується. Кожний GitHub Release містить лише:

- `MedicalCheckIn-Setup-X.Y.Z.exe` — інсталятор;
- `MedicalCheckIn-X.Y.Z-portable.exe` — self-contained portable-збірка;
- `latest.json` — версія, URL assets, опис і SHA256 інсталятора.

`.nupkg` використовується Velopack лише тимчасово під час локальної побудови Setup і не завантажується в цей репозиторій.
