<p align="center"><img src="rasmlar/belgi.png" width="96" alt="ildiz belgisi"></p>
<h1 align="center">ildiz</h1>
<p align="center">Kali Linux tayyor turgan terminal. Mac va Windows uchun, bepul.</p>
<p align="center"><a href="#ornatish">Oʻrnatish</a> · <a href="#tugmalar">Tugmalar</a> · <a href="#buyruqlar">Buyruqlar</a> · <a href="#savollar">Savollar</a> · <a href="https://ildiz.cc">ildiz.cc</a></p>

![ildiz oynasi: uchta terminal yonma-yon](rasmlar/bosh.png)

**ildiz** oʻz kompyuteringizda alohida Kali Linux ochadi. Virtual mashina sozlash, ISO yuklash yoki diskni boʻlish kerak emas: bitta qator kod bilan oʻrnatasiz va terminalda ishlayverasiz. Roʻyxatdan oʻtish shart emas.

> *ildiz is a free terminal app with a ready-to-use Kali Linux for macOS (Apple silicon) and Windows 10/11. The interface is available in Uzbek, English and Russian.*

## Imkoniyatlar

- **Haqiqiy Kali.** Rasmiy Kali obrazi, `apt` va `sudo` bilan. Xohlagan dasturingizni oʻrnatasiz.
- **Tablar va boʻlinadigan ekran.** Bir oynada istagancha terminal.
- **15 ta mavzu**, shaffof oyna, shrift oʻlchami.
- **Asboblar bir bosishda.** nmap, sqlmap, hydra, metasploit kabi 130 dan ortiq asbob roʻyxatdan bittalab yoki toʻplam boʻlib oʻrnatiladi.
- **Xavfsiz ajratilgan.** Kali'da biror narsa buzilsa, `ildiz reset` uni toza holatga qaytaradi. Kali kompyuteringizdagi fayllarni koʻrmaydi.
- **Bitta papka orqali fayl almashish.** Xohlasangiz, kompyuteringizdagi bitta papkani (masalan, Desktop) tanlaysiz va u Kali'da `~/kompyuter` boʻlib chiqadi. Kali undagi fayllarni oʻzgartira va oʻchira oladi, shuning uchun boshida oʻchiq turadi.
- **Tez ochiladi.** Kali fonda kutib turadi, fayllaringiz va oʻrnatgan dasturlaringiz saqlanadi.

![Mavzular tanlanadigan oyna](rasmlar/mavzular.png)

<a id="ornatish"></a>
## Oʻrnatish

**Mac.** Terminal'ni oching va shu qatorni qoʻying:

```bash
curl -fsSL https://ildiz.cc/yuklab/ornat.sh | bash
```

**Windows.** Start menyusiga `PowerShell` deb yozib oching (administrator boʻlish shart emas) va shu qatorni qoʻying:

```powershell
irm https://ildiz.cc/yuklab/ornat.ps1 | iex
```

Skript dasturning butunligini ildiz.cc dagi nazorat xeshi bilan solishtiradi, keyin joylaydi.

Keyin **ildiz** ilovasini oching va oʻzingizga nom tanlang. Kali birinchi ochilishda yuklanadi (taxminan 250 MB), bu faqat bir marta boʻladi.

| | Mac | Windows |
|---|---|---|
| Tizim | macOS 14 yoki yangi | Windows 11 yoki Windows 10 (2004 va yangi) |
| Protsessor | Apple M1 va undan yuqorilari | 64 bitli Intel yoki AMD (ARM uchun ham bor, lekin u hali sinalmagan) |
| Xotira | kamida 8 GB | kamida 8 GB |
| Boʻsh joy | kamida 10 GB | kamida 10 GB |

Windows'da Kali WSL orqali ishlaydi. U kompyuteringizda boʻlmasa, ilova **oʻrnatish** tugmasini koʻrsatadi: bosing, Windows soʻragan ruxsatni bering va kompyuterni bir marta oʻchirib yoqing.

<a id="ochilmasa"></a>
### Windows'da ochilmasa

1. **"WSL oʻrnatilmagan" deyilsa:** ilovadagi tugmani bosing yoki terminalda `ildiz wsl` deb yozing, keyin kompyuterni oʻchirib yoqing.
2. **Virtualizatsiya oʻchiq boʻlsa:** `Ctrl+Shift+Esc` → *Performance* → *CPU* boʻlimida *Virtualization: Enabled* turishi kerak. *Disabled* boʻlsa, uni BIOS'da yoqing (Intel'da *Intel VT-x*, AMD'da *SVM Mode* deb ataladi).
3. **Windows yoki antivirus ogohlantirsa:** dastur hali Microsoft imzosiga ega emas, shuning uchun koʻk oyna chiqishi mumkin. Faqat yuqoridagi qator bilan oʻrnatgan boʻlsangiz, *More info* → *Run anyway* ni bosing. Antivirusni oʻchirmang.
4. **Baribir ochilmasa:** `ildiz doctor` natijasini [Issues](../../issues) ga yozing.

Kompyuteringiz mos kelishini `ildiz doctor` tekshirib beradi. Yangilash uchun oʻsha oʻrnatish kodini qayta ishga tushiring yoki `ildiz yangila` deb yozing, fayllaringiz joyida qoladi.

<a id="tugmalar"></a>
## Tugmalar

| Amal | Mac | Windows |
|---|---|---|
| Yangi tab | `⌘T` | `Ctrl+Shift+T` |
| Oʻngga boʻlish | `⌘D` | `Ctrl+Shift+D` |
| Pastga boʻlish | `⇧⌘D` | `Ctrl+Shift+E` |
| Terminalni kattalashtirish | `⇧⌘↩` | `Ctrl+Shift+Enter` |
| Terminalni yopish | `⌘W` | `Ctrl+Shift+W` |
| Hamma amallar | `⌘K` | `Ctrl+Shift+P` |
| Sozlamalar | `⌘,` | `Ctrl+,` |

<a id="buyruqlar"></a>
## Buyruqlar

ildiz'ni oddiy terminaldan ham boshqarish mumkin:

```text
ildiz                 Kali terminalini ochish
ildiz run <buyruq>    Kali ichida bitta buyruq bajarish
ildiz asbob           asboblar roʻyxati; ildiz asbob sqlmap oʻrnatadi
ildiz papka <yoʻl>    kompyuterdagi papkani Kali'da ~/kompyuter qilib ochish
ildiz stop            toʻxtatish
ildiz doctor          kompyuter tayyorligini tekshirish
ildiz reset           Kali'ni toza holatga qaytarish (undagi fayllar oʻchadi)
```

## Oʻrganmoqchimisiz?

[ildiz.cc](https://ildiz.cc) oʻzbek tilidagi kiberxavfsizlik platformasi. Hisobingizni ilovaga ulasangiz, dars lablari shu oynaning oʻzida ochiladi. Terminalning oʻzi hisobsiz ham ishlaydi.

<a id="savollar"></a>
## Savollar

**Asosiy tizimimga taʼsir qiladimi?** Yoʻq. Kali alohida virtual mashinada (Windows'da alohida WSL tizimida) turadi.

**Qanday oʻchiriladi?** Windows'da: *Settings → Apps → ildiz → Uninstall*. Mac'da: `ildiz stop --toliq` deb yozing, `ildiz` ilovasini va `~/Library/Application Support/ildiz` papkasini oʻchiring. Bunda Kali ichidagi fayllar ham oʻchadi.

**Kod ochiqmi?** Hozircha yoʻq. Bu yerda tayyor dastur, yangiliklar va xatolar roʻyxati turadi.

**Xato topdim.** [Issues](../../issues) boʻlimiga yozing: tizimingiz, `ildiz versiya` va `ildiz doctor` natijasini qoʻshing. Parol va shaxsiy maʼlumot yozmang.

## Muhim

Asboblarni faqat oʻzingizniki yoki yozma ruxsat berilgan tizimlarda ishlating.

Kali Linux — OffSec kompaniyasining savdo belgisi. ildiz mustaqil loyiha, OffSec bilan bogʻliq emas.
