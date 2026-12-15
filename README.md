<a id="russian"></a>

<p align="center">
  <img src="media/avelir.png" alt="Avelir" width="100%">
</p>

<p align="center">
  <strong>Скачать Avelir -</strong> VPN-клиент для вашей подписки.
</p>

<p align="center">
  <a href="https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-Setup.exe"><img src="media/windows.png" width="226" alt="Скачать для Windows · EXE, x64"></a>
  <a href="https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-x86_64.AppImage"><img src="media/linux.svg" width="226" alt="Скачать для Linux · AppImage, x64"></a>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=app.avelir.vpn"><img src="media/play.png" width="226" alt="Установить на Android из Google Play"></a>
  <a href="https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir.apk"><img src="media/android.png" width="226" alt="Скачать для Android · APK, ARM64"></a>
</p>

<p align="center">
  <a href="#windows">Windows</a>&ensp;·&ensp; <a href="#android">Android</a>&ensp;·&ensp; <a href="#linux">Linux</a>&ensp;·&ensp; <a href="#start">Как&nbsp;подключиться</a>&ensp;·&ensp; <a href="#user-content-english">English</a>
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

**[Скачать AppImage для Linux x64](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-x86_64.AppImage)** · Ubuntu, Debian, Linux Mint, Fedora и Arch Linux

В свойствах файла разрешите запуск как программы и откройте его двойным щелчком. При первом запуске подтвердите установку службы VPN и разрешите доступ к ней. Сам Avelir запускайте без `sudo`.

<details>
<summary><b>Запуск AppImage из терминала, требования и удаление</b></summary>

Откройте терминал в папке загрузок и выполните

```sh
chmod +x Avelir-x86_64.AppImage
./Avelir-x86_64.AppImage
```

Нужны glibc 2.34 или новее, GTK 3 и systemd. Для установки службы нужны pkexec и графический агент polkit. При ошибке FUSE попробуйте `./Avelir-x86_64.AppImage --appimage-extract-and-run`.

Если Avelir уже установлен из пакета, AppImage использует его службу. Удаление файла AppImage оставляет службу в системе. Чтобы удалить установленную через AppImage службу, отключите VPN, закройте Avelir и удалите пакет `avelir-service` через менеджер пакетов.

</details>

<details>
<summary><b>Другие способы установки для Linux x64 · DEB, RPM и pacman</b></summary>

| Система | Скачать |
| --- | --- |
| Ubuntu, Debian, Linux Mint | [Пакет DEB](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.deb) |
| Fedora | [Пакет RPM](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.rpm) |
| Arch Linux | [Пакет для pacman](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.pkg.tar.zst) |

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

<details>
<summary><b>English · Downloads and setup</b></summary>

<a id="english"></a>

<p align="center">
  <img src="media/avelir.png" alt="Avelir" width="100%">
</p>

<p align="center">
  <strong>Download Avelir -</strong> a VPN client for your subscription.
</p>

<p align="center">
  <a href="https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-Setup.exe"><img src="media/en/windows.png" width="226" alt="Download the Windows installer · EXE, x64"></a>
  <a href="https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-x86_64.AppImage"><img src="media/linux.svg" width="226" alt="Download for Linux · AppImage, x64"></a>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=app.avelir.vpn"><img src="media/en/play.png" width="226" alt="Install on Android from Google Play"></a>
  <a href="https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir.apk"><img src="media/en/android.png" width="226" alt="Download the Android APK · ARM64"></a>
</p>

<p align="center">
  <a href="#windows-1">Windows</a>&ensp;·&ensp; <a href="#android-1">Android</a>&ensp;·&ensp; <a href="#linux-1">Linux</a>&ensp;·&ensp; <a href="#connect">How&nbsp;to&nbsp;connect</a>&ensp;·&ensp; <a href="#russian">Русский</a>
</p>

## Windows

| System | Download |
| --- | --- |
| Windows · x64 | [EXE installer](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-Setup.exe) |

<details>
<summary><b>How to install Avelir on your PC</b></summary>

1. Download the installer and open your **Downloads** folder.
2. Run `Avelir-Setup.exe`. You’ll need administrator rights to install Avelir.
3. Follow the setup instructions. When installation is complete, open **Start** and select **Avelir**.

</details>

## Android

| Installation method | Download |
| --- | --- |
| From the store | [Open Google Play](https://play.google.com/store/apps/details?id=app.avelir.vpn) |
| Direct download · Android 7+ on ARM64 | [Download APK](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir.apk) |

<details>
<summary><b>How to install Avelir on your phone</b></summary>

**From Google Play**

1. Open the Avelir page in Google Play on your phone.
2. Tap **Install**. Once installation is complete, tap **Open**.

**If Google Play is unavailable**

1. Download `Avelir.apk` to your phone.
2. Open **Files**, go to **Downloads** and tap `Avelir.apk`.
3. Tap **Install**, then **Open**.

If you installed Avelir from Google Play, use the store for updates.

</details>

## Linux

**[Download the Linux x64 AppImage](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/Avelir-x86_64.AppImage)** · Ubuntu, Debian, Linux Mint, Fedora and Arch Linux

Open the file properties, allow execution as a program and double-click the file. On first launch, approve installation of the VPN service and grant access to it. Run Avelir without `sudo`.

<details>
<summary><b>Running the AppImage from a terminal, requirements and removal</b></summary>

Open a terminal in your downloads folder and run

```sh
chmod +x Avelir-x86_64.AppImage
./Avelir-x86_64.AppImage
```

You need glibc 2.34 or later, GTK 3 and systemd. Service setup requires pkexec and a graphical polkit agent. If you see a FUSE error, try `./Avelir-x86_64.AppImage --appimage-extract-and-run`.

If you already installed Avelir using a native package, the AppImage uses its service. Deleting the AppImage leaves the service installed. To remove the service installed by the AppImage, disconnect the VPN, quit Avelir and uninstall `avelir-service` with your package manager.

</details>

<details>
<summary><b>Other Linux x64 installation options · DEB, RPM and pacman</b></summary>

| Distribution | Download |
| --- | --- |
| Ubuntu, Debian, Linux Mint | [DEB package](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.deb) |
| Fedora | [RPM package](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.rpm) |
| Arch Linux | [pacman package](https://github.com/AdaptGroup-LLC/Avelir/releases/latest/download/avelir.pkg.tar.zst) |

Open a terminal in the folder where you saved the package. Run only the command for your distribution.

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

After installation, add your user account to the group that manages VPN connections.

```sh
sudo usermod -aG avelir "$USER"
```

Sign out of Linux and sign back in. Open Avelir from the applications menu.

</details>

<a id="connect"></a>
## Your first connection

1. Copy the subscription link from your VPN provider.
2. Open Avelir, select **Add a provider**, paste the link and select **Add**.
3. Keep **Automatic** selected or choose a server yourself. Select **Connect** and approve the system VPN prompt if it appears.

<details>
<summary><b>Where do I get a link? What if I can’t connect?</b></summary>

Your VPN provider usually lists the subscription link in your account or sends it to you when you subscribe. If you run your own server, you can add its link instead.

If you see an error, email [support@adaptgroup.org](mailto:support@adaptgroup.org) with your operating system, Avelir version and the error message. Hide subscription links, keys and QR codes in screenshots.

</details>

---

[All releases](https://github.com/AdaptGroup-LLC/Avelir/releases) · [SHA-256 checksums](https://github.com/AdaptGroup-LLC/Avelir/releases/latest) · [Support](mailto:support@adaptgroup.org) · [Privacy policy](https://avelir.app/privacy/)

</details>

---

[Все версии](https://github.com/AdaptGroup-LLC/Avelir/releases) · [Суммы SHA-256](https://github.com/AdaptGroup-LLC/Avelir/releases/latest) · [Поддержка](mailto:support@adaptgroup.org) · [Конфиденциальность](https://avelir.app/privacy/)
