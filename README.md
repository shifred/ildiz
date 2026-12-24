<p align="center"><img src="rasmlar/belgi.png" width="96" alt="ildiz belgisi"></p>
<h1 align="center">ildiz</h1>
<p align="center">Kali Linux tayyor turgan terminal. Mac uchun, bepul. Windows varianti tez orada.</p>
<p align="center"><a href="#ornatish">Oʻrnatish</a> · <a href="#tugmalar">Tugmalar</a> · <a href="#buyruqlar">Buyruqlar</a> · <a href="#savollar">Savollar</a> · <a href="https://ildiz.cc">ildiz.cc</a></p>

![ildiz oynasi: uchta terminal yonma-yon](rasmlar/bosh.png)

**ildiz** oʻz kompyuteringizda alohida Kali Linux ochadi. Virtual mashina sozlash, ISO yuklash yoki diskni boʻlish kerak emas: bitta qator kod bilan oʻrnatasiz va terminalda ishlayverasiz. Roʻyxatdan oʻtish shart emas.

> *ildiz is a free terminal app with a ready-to-use Kali Linux for macOS (Apple silicon). Windows version is coming soon. The interface is available in Uzbek, English and Russian.*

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

Mac'da Terminal'ni oching va shu qatorni qoʻying:

```bash
curl -fsSL https://ildiz.cc/yuklab/ornat.sh | bash
```

Skript dasturni shu repodagi [Releases](../../releases) dan oladi va butunligini ildiz.cc dagi nazorat xeshi bilan solishtiradi. Parol soʻramaydi.

Keyin **ildiz** ilovasini oching va oʻzingizga nom tanlang. Kali birinchi ochilishda yuklanadi (taxminan 250 MB), bu faqat bir marta boʻladi.

| | Kerak |
|---|---|
| Tizim | macOS 14 yoki yangi |
| Protsessor | Apple M1 yoki yangi |
| Xotira | kamida 8 GB |
| Boʻsh joy | kamida 10 GB |

**Windows:** ilova qurilgan, hozir sinovda. Tayyor boʻlgach, shu yerda eʼlon qilinadi.

Kompyuteringiz mos kelishini `ildiz doctor` tekshirib beradi. Yangilash uchun oʻsha oʻrnatish kodini qayta ishga tushiring yoki `ildiz yangila` deb yozing, fayllaringiz joyida qoladi.

<a id="tugmalar"></a>
## Tugmalar

| Amal | Mac |
|---|---|
| Yangi tab | `⌘T` |
| Oʻngga boʻlish | `⌘D` |
| Pastga boʻlish | `⇧⌘D` |
| Terminalni kattalashtirish | `⇧⌘↩` |
| Terminalni yopish | `⌘W` |
| Hamma amallar | `⌘K` |
| Sozlamalar | `⌘,` |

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

**Asosiy tizimimga taʼsir qiladimi?** Yoʻq. Kali alohida virtual mashinada turadi.

**Qanday oʻchiriladi?** `ildiz stop --toliq` deb yozing, `ildiz` ilovasini va `~/Library/Application Support/ildiz` papkasini oʻchiring. Bunda Kali ichidagi fayllar ham oʻchadi.

**Kod ochiqmi?** Hozircha yoʻq. Bu yerda tayyor dastur, yangiliklar va xatolar roʻyxati turadi.

**Xato topdim.** [Issues](../../issues) boʻlimiga yozing: tizimingiz, `ildiz versiya` va `ildiz doctor` natijasini qoʻshing. Parol va shaxsiy maʼlumot yozmang.

## Muhim

Asboblarni faqat oʻzingizniki yoki yozma ruxsat berilgan tizimlarda ishlating.

Kali Linux — OffSec kompaniyasining savdo belgisi. ildiz mustaqil loyiha, OffSec bilan bogʻliq emas.
