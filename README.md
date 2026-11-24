<p align="center">
  <img src="./assets/lunax-logo.png" width="96" height="96" alt="Lunax logo" />
</p>

<h1 align="center">Lunax Releases</h1>

<p align="center">
  <strong>Resmi Windows Masaüstü ve Android Dağıtım Deposu</strong><br />
  Official Windows Desktop &amp; Android Release Distribution
</p>

<p align="center">
  <a href="https://github.com/jagwey/lunax-releases/releases/latest"><strong>Son Sürümü İndir / Latest Release</strong></a> ·
  <a href="https://github.com/jagwey/lunax-releases/releases">Tüm Sürümler / All Releases</a> ·
  <a href="#türkçe">Türkçe</a> ·
  <a href="#english">English</a>
</p>

---

<a id="türkçe"></a>

## Türkçe

**Lunax**, Windows masaüstü, Web ve Android eşlikçi uygulaması üzerinden yerel yapay zekâ ajanlarınızı tek bir hızlı çalışma alanında birleştiren kişisel çoklu ajan yapay zekâ işletim ortamıdır.

Bu herkese açık dağıtım deposu (`jagwey/lunax-releases`), **Lunax** için resmi derlenmiş Windows kurulum paketlerini, Android eşlikçi APK dosyalarını ve doğrulama özetlerini (`SHA256SUMS.txt`) yayımlar.

### Öne Çıkan Özellikler

- **Çoklu Ajan Çalışma Alanı:** Claude Code, Codex, Antigravity, Cursor, OpenCode, Grok, Kiro, Pi, Muse Code, fx ve ACP uyumlu ajanları kendi aboneliklerinizle tek arayüzden yönetin.
- **Windows Masaüstü + Web + Android:** Yerel sunucu çekirdeği; Windows Electron masaüstü uygulaması, Web istemcisi ve Android eşlikçi (`com.jagwey.lunax`) ile aynı oturumları senkronize eder.
- **Lunax Vision v2:** 3B avuç-düzlemi normalizasyonu, gerçek `dcutoff` filtreli `OneEuroFilter`, tıklama öncesi imleç dondurma (pre-pinch freeze), deterministik el hareketi durum makinesi, FaceGuard / GameGuard koruması ve tek dokunuşla donanım kamera kapatma (`E-STOP`).
- **Git & Güvenli Kontrol Noktaları:** Her oturum için izole Git worktree, satır içi fark incelemesi, otomatik kontrol noktaları ve tek tıkla commit/PR akışı.
- **Güvenli Uzaktan Erişim:** Telefonunuzdan veya uzak tarayıcınızdan yerel ağ (LAN), Tailscale veya SSH üzerinden tek kullanımlık eşleştirme bağlantılarıyla güvenli kontrol.
- **Yerel ve Gizlilik Odaklı:** Tüm verileriniz ve anahtarlarınız kendi bilgisayarınızda kalır.

### İndirme ve Kurulum

1. [Son Sürüm (Latest Release)](https://github.com/jagwey/lunax-releases/releases/latest) sayfasını açın.
2. **Windows (64-bit):** `Lunax-Setup-<sürüm>-x64.exe` kurulum dosyasını indirip çalıştırın.
3. **Android:** `Lunax-<sürüm>-android.apk` (`com.jagwey.lunax`) dosyasını cihazınıza kurun ve masaüstü uygulamasındaki eşleştirme koduyla bağlayın.
4. *(İsteğe bağlı)* İndirilen dosyaların bütünlüğünü sürüm sayfasındaki `SHA256SUMS.txt` ile doğrulayın:
   ```powershell
   Get-FileHash .\Lunax-Setup-*.exe -Algorithm SHA256
   ```

---

<a id="english"></a>

## English

**Lunax** is a personal multi-agent AI operating environment that runs local coding and automation agents on your machine behind one unified workspace for **Windows Desktop**, **Web**, and **Android**.

This public repository (`jagwey/lunax-releases`) distributes official signed/packaged Windows installers, Android companion APK builds, and SHA-256 checksums for **Lunax**.

### Highlights

- **Multi-Agent Workspace:** Orchestrate Claude Code, Codex, Antigravity, Cursor, OpenCode, Grok, Kiro, Pi, Muse Code, fx, and any ACP agent using your own subscriptions.
- **Cross-Device Continuity:** One local orchestration server powers the Windows desktop app, web UI, and Android companion (`com.jagwey.lunax`) in real time.
- **Lunax Vision v2:** Isolated camera/hand perception sidecar with 3D palm-plane normalization, true `dcutoff` OneEuro filtering, pre-pinch freeze, FaceGuard & GameGuard protection, and instant hardware camera kill (`E-STOP`).
- **Built-In Git Safety:** Per-thread worktrees, diff review, automatic per-turn checkpoints, and streamlined commit/push workflows.
- **Remote Access:** Connect from your phone or another machine over LAN, Tailscale, or SSH with scoped pairing tokens.

### Download & Install

1. Open the [Latest Release](https://github.com/jagwey/lunax-releases/releases/latest) page.
2. **Windows (x64):** Download and run `Lunax-Setup-<version>-x64.exe`.
3. **Android:** Install `Lunax-<version>-android.apk` (`com.jagwey.lunax`) and pair it with your running desktop server.
4. *(Optional)* Verify checksums against `SHA256SUMS.txt` attached to the release.
