<p align="center">
  <img src="media/avelir.png" alt="Avelir" width="100%">
</p>

<p align="center">
  <strong>Скачать Avelir -</strong> VPN-клиент для вашей подписки.
</p>

<p align="center">
  <a href="https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-Setup.exe"><img src="media/windows.png" width="226" alt="Скачать для Windows · EXE, x64"></a>
  <a href="https://play.google.com/store/apps/details?id=app.avelir.vpn"><img src="media/play.png" width="226" alt="Установить на Android из Google Play"></a>
  <a href="https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir.apk"><img src="media/android.png" width="226" alt="Скачать для Android · APK, ARM64"></a>
</p>

<p align="center">
  <a href="#windows">Windows</a> · <a href="#android">Android</a> · <a href="#linux">Linux</a> · <a href="#start">Как подключиться</a> · <a href="#english">English</a>
</p>

## Windows

| Система | Скачать |
| --- | --- |
| Windows · x64 | [Установщик EXE](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-Setup.exe) |

<details>
<summary><b>Как установить на компьютере</b></summary>

1. Скачайте установщик и откройте папку «Загрузки».
2. Запустите `Avelir-Setup.exe`. Для установки потребуются права администратора.
3. Следуйте подсказкам мастера. После установки откройте меню «Пуск» и выберите **Avelir**.

</details>

## Android

| Способ установки | Скачать |
| --- | --- |
| Через магазин | [Открыть Google Play](https://play.google.com/store/apps/details?id=app.avelir.vpn) |
| Без магазина · Android 7+ и ARM64 | [Скачать APK](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir.apk) |

<details>
<summary><b>Как установить на телефоне</b></summary>

**Через Google Play**

1. Откройте страницу Avelir в Google Play на телефоне.
2. Нажмите **«Установить»**, дождитесь окончания загрузки и нажмите **«Открыть»**.

**Если Google Play недоступен**

1. Скачайте `Avelir.apk` на телефон.
2. Откройте приложение «Файлы», перейдите в «Загрузки» и нажмите на `Avelir.apk`.
3. Выберите **«Установить»**, затем **«Открыть»**.

Если Avelir уже установлен из Google Play, обновляйте его через магазин.

</details>

## Linux

Выберите свой дистрибутив. Все пакеты подходят для компьютеров x64.

| Система | Скачать |
| --- | --- |
| Ubuntu, Debian, Linux Mint | [Пакет DEB](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.deb) |
| Fedora | [Пакет RPM](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.rpm) |
| Arch Linux | [Пакет для pacman](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.pkg.tar.zst) |

<details>
<summary><b>Как установить в Linux и разрешить подключение к VPN</b></summary>

Откройте терминал в папке со скачанным файлом. Выполните только команду для вашей системы.

**Ubuntu, Debian, Linux Mint**
```sh
sudo apt install ./avelir.deb
```

**Fedora**
```sh
sudo dnf install ./avelir.rpm
```

**Arch Linux**
```sh
sudo pacman -U ./avelir.pkg.tar.zst
```

После установки добавьте своего пользователя в группу, которая может управлять VPN.

```sh
sudo usermod -aG avelir "$USER"
```

Выйдите из учётной записи Linux и войдите снова. Откройте Avelir из меню приложений.

</details>

<a id="start"></a>
## Первое подключение

1. Скопируйте ссылку на подписку у своего провайдера.
2. Откройте Avelir, нажмите **«Добавить провайдера»**, вставьте ссылку и нажмите **«Добавить»**.
3. Оставьте **«Автовыбор»** или выберите сервер вручную. Нажмите **«Подключиться»** и подтвердите запрос системы, если он появится.

<details>
<summary><b>Где взять ссылку и что делать, если подключение не удалось?</b></summary>

Ссылку выдаёт ваш VPN-провайдер. Обычно она находится в личном кабинете или в сообщении после оформления подписки. Если у вас свой сервер, можно добавить ссылку на него.

Если приложение показывает ошибку, напишите на [support@adaptgroup.org](mailto:support@adaptgroup.org). Укажите систему, версию Avelir и текст ошибки. Скройте ссылку подписки, ключи и QR-код на снимках экрана.

</details>

<a id="english"></a>
<details>
<summary><b>English · Downloads and setup</b></summary>

Avelir is a VPN client. You need a subscription link from your provider or a server of your own.

- **Windows x64** — [Download the installer](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-Setup.exe) and run it.
- **Android** — [Install from Google Play](https://play.google.com/store/apps/details?id=app.avelir.vpn) or [download the APK](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir.apk) for Android 7+ on ARM64 devices.
- **Linux x64** — [Debian, Ubuntu and Mint](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.deb) · [Fedora](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.rpm) · [Arch](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.pkg.tar.zst). After installing, run `sudo usermod -aG avelir "$USER"`, sign out and sign back in.

Open **Add a provider**, paste your subscription link and select **Add**. Choose a server or use automatic selection, then tap **Connect**. Approve the system VPN prompt if asked.

For help, email [support@adaptgroup.org](mailto:support@adaptgroup.org). Keep subscription links and QR codes private.

</details>

---

[Все версии](https://github.com/AdaptGroup-LLC/Avelir/releases) · [Суммы SHA-256](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/SHA256SUMS.txt) · [Поддержка](mailto:support@adaptgroup.org) · [Конфиденциальность](https://avelir.app/privacy/)
