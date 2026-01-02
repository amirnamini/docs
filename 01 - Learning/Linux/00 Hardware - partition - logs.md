# سخت‌افزار و مدیریت سیستم لینوکس

#hardware #linux #system-administration #lpic

---

## فریمور مادربورد (Motherboard Firmwares)

### 1. BIOS (Basic Input/Output System)
- سیستم منوی متنی
- بوت کردن کامپیوتر از طریق Bootloader
- استفاده از اولین سکتور پارتیشن اول هارد دیسک ([[MBR]])

### 2. UEFI (Unified Extensible Firmware Interface)
- نسل جدید فریمور مادربورد
- رابط گرافیکی پیشرفته
- پشتیبانی از دیسک‌های بزرگ‌تر از 2TB
- امنیت بیشتر با قابلیت Secure Boot
- سرعت بوت بالاتر

---

## دستگاه‌های جانبی (Peripheral Devices)

### PCI (Peripheral Component Interconnect)

#### انواع PCI:
- **PCI-Express** (سریع‌ترین)
- **PCI 32-bit** (استاندارد)
- **PCI-X** (نسخه توسعه یافته)

#### هارد دیسک‌های داخلی:

**PATA (Parallel ATA)**
- تکنولوژی قدیمی
- کابل‌های عریض 40 یا 80 رشته‌ای

**SATA (Serial ATA)**
- انتقال سریال داده
- تا 4 دستگاه قابل اتصال
- کابل‌های نازک‌تر

**SCSI (Small Computer System Interface)**
- انتقال موازی داده
- تا 8 دستگاه قابل اتصال
- استفاده در سرورها

#### کارت‌های شبکه و ارتباطات:
- **Network Cards**: اتصال RJ45
- **Wireless Cards**: استاندارد IEEE 802.11
- **Bluetooth**: ارتباط بی‌سیم کوتاه برد

#### سخت‌افزار چندرسانه‌ای:
- **Video Accelerators**: پردازشگر گرافیک
- **Audio Cards**: کارت‌های صوتی

---

### USB (Universal Serial Bus)

#### انواع کانکتورها:

**Type Standard:**
- Type A: استاندارد (رایج‌ترین)
- Type B: چاپگرها
- Type B USB3: نسخه پرسرعت
- Type C: جدیدترین استاندارد، دوطرفه

**Type Mini:**
- Mini A
- Mini B

**Type Micro:**
- Micro A
- Micro B
- Micro B USB3

#### نسخه‌های USB و سرعت:
| نسخه | سرعت انتقال |
|------|-------------|
| USB 1.x | 12 Mbps |
| USB 2.0 | 480 Mbps |
| USB 3.x | 20 Gbps |

---

### GPIO (General Purpose Input/Output)

- کنترل دستگاه‌های جانبی
- استفاده در سیستم‌های تعبیه شده
- **مثال**: Raspberry Pi برای پروژه‌های IoT و کنترل سخت‌افزار

---

## سیستم‌های فایل شبه (Pseudo File Systems)

### `/sys` - Sysfs
- سیستم فایل شبه
- اطلاعات سخت‌افزاری و درایورها
- رابط کاربری با kernel

### `/dev` - Udev
- مدیریت دستگاه‌ها در فضای کاربر
- ایجاد و مدیریت دینامیک فایل‌های دستگاه
- قوانین سفارشی برای شناسایی سخت‌افزار

### D-Bus (Desktop Bus)
- سیستم پیام‌رسانی بین برنامه‌ها
- ارتباط ساده و استاندارد
- استفاده در محیط‌های گرافیکی

---

## دایرکتوری `/proc`

مکانی که kernel تنظیمات و ویژگی‌های خود را نگه می‌دارد:

- ✅ ساخته شده در RAM
- ✅ فایل‌ها قابل نوشتن
- ✅ اطلاعات زنده سیستم

### محتویات مهم:
- **IRQ** (Interrupt Requests): درخواست‌های وقفه
- **I/O Ports**: آدرس‌های حافظه برای ارتباط CPU با دستگاه‌ها
- **DMA** (Direct Memory Access): دسترسی مستقیم به حافظه (سریع‌تر از I/O)
- **Process Information**: اطلاعات پردازش‌ها
- **Network Settings**: تنظیمات شبکه

---

## دستورات بررسی سخت‌افزار

### نمایش دستگاه‌ها:

```bash
# نمایش دستگاه‌های USB
lsusb

# نمایش سخت‌افزار PCI (GPU, CPU, ...)
lspci

# نمایش دستگاه‌های بلوکی (هارد، فلش، ...)
lsblk

# نمایش جزئیات کامل سخت‌افزار
lshw
```

### مدیریت ماژول‌های Kernel:

```bash
# نمایش ماژول‌های بارگذاری شده
lsmod

# حذف ماژول
rmmod module_name

# نصب ماژول
insmod module.ko

# بارگذاری هوشمند ماژول (با وابستگی‌ها)
modprobe module_name
```

---

## فرآیند بوت سیستم (Boot Process)

### مراحل بوت:

1. **Firmware (POST)**
   - Power-On Self-Test
   - بررسی سخت‌افزار توسط مادربورد

2. **Bootloader**
   - بارگذاری Bootloader (مثل GRUB)
   - نمایش منوی انتخاب سیستم‌عامل

3. **Kernel**
   - بارگذاری هسته لینوکس
   - شروع مدیریت سخت‌افزار

4. **Root Filesystem**
   - بارگذاری سیستم فایل ریشه
   - آماده‌سازی محیط اصلی

5. **Init System**
   - شروع سرویس‌ها
   - راه‌اندازی: وب‌سرور، رابط گرافیکی، شبکه، ...

---

## مدیریت لاگ‌ها با Journalctl

```bash
# بررسی لاگ‌های kernel
journalctl -k

# بررسی لاگ‌های بوت فعلی
journalctl -b

# نمایش لاگ‌های قبلی
journalctl -u kernel

# لاگ‌های 10 دقیقه اخیر
journalctl -S "10min ago"

# لاگ‌های یک روز اخیر
journalctl -S -1d

# آخرین لاگ‌ها با جزئیات
journalctl -xe

# لاگ‌های سرویس خاص
journalctl -u ntp

# لاگ‌های پردازش خاص
journalctl _PID=1234

# 10 خط آخر
journalctl -n 10

# بدون صفحه‌بندی
journalctl --no-pager
```

---

## Init System و Systemd

### پیدا کردن Init:

```bash
# مسیر init
which init
# خروجی: /usr/sbin/init

# بررسی پردازش شماره 1
ps -p 1

# درخت پردازش‌ها
pstree

# نمایش با صفحه‌بندی
pstree | less
```

### مدیریت با Systemctl:

```bash
# لیست واحدها
systemctl list-units

# لیست targetها
systemctl list-units --type=target

# نمایش target پیش‌فرض
systemctl get-default

# لیست فایل‌های واحد
systemctl list-unit-files

# نمایش محتوای سرویس
systemctl cat cups
```

---

## کنترل سرویس‌ها

### دستورات مدیریتی:

```bash
# توقف سرویس
systemctl stop sshd

# شروع سرویس
systemctl start sshd

# وضعیت سرویس
systemctl status sshd

# بررسی فعال بودن
systemctl is-active sshd

# راه‌اندازی مجدد
systemctl restart sshd

# بارگذاری مجدد تنظیمات
systemctl reload sshd

# بارگذاری مجدد daemon
systemctl daemon-reload

# فعال‌سازی در بوت
systemctl enable sshd

# غیرفعال‌سازی در بوت
systemctl disable sshd

# بررسی خرابی
systemctl is-failed sshd
```

---

## Target در Systemd

**Target**: لیستی از سرویس‌ها برای راه‌اندازی

### مثال: `graphical.target`

```ini
[Unit]
Description=Graphical Interface
Documentation=man:systemd.special
Requires=multi-user.target
Wants=display-manager.service
Conflicts=rescue.service rescue.target
After=multi-user.target rescue.service display-manager.service
AllowIsolate=yes
```

### مثال سرویس: `cups.service`

```ini
[Unit]
Description=CUPS Scheduler
Documentation=man:cupsd
After=network.target nss-user-lookup.target
Requires=cups.socket

[Service]
ExecStart=/usr/sbin/cupsd -l
Type=notify
Restart=on-failure

[Install]
Also=cups.socket cups.path
WantedBy=printer.target multi-user.target
```

---

## خاموش کردن سیستم

### دستور Shutdown:

```bash
shutdown [option] [time] [message]
```

#### گزینه‌ها:

| گزینه | عملکرد |
|-------|---------|
| `-H` | Halt (توقف) |
| `-P` | Power off (خاموش) |
| `-r` | Reboot (راه‌اندازی مجدد) |
| `-h` | Power off (خاموش) |

#### مثال‌ها:

```bash
# خاموش کردن بعد از 5 دقیقه با پیام
shutdown -P 5 "System going down for maintenance"

# راه‌اندازی مجدد فوری
shutdown -r now

# لغو shutdown
shutdown -c
```

---

## ACPI (Advanced Configuration and Power Interface)

- استاندارد مدیریت برق
- کنترل حالت‌های خواب و هایبرنیت
- مدیریت باتری در لپ‌تاپ‌ها

---

## Message of the Day

**فایل**: `/etc/motd`

- پیام نمایش داده شده هنگام ورود SSH
- قابل سفارشی‌سازی برای نمایش اطلاعات سیستم

---

## طراحی پارتیشن‌بندی (Hard Disk Layout)

### ساختار دایرکتوری‌های لینوکس:

| دایرکتوری | توضیحات |
|-----------|---------|
| `/bin` | دستورات ضروری باینری (wget, ping, grep, ...) |
| `/boot` | فایل‌های استاتیک Bootloader (grub.cfg, initramfs, vmlinuz) |
| `/dev` | فایل‌های دستگاه (CPU, keyboard, hard, ...) |
| `/etc` | تنظیمات سیستم (dhcp, ssh, cups, kernel, openvpn, ...) |
| `/home` | دایرکتوری خانگی کاربران |
| `/lib` | کتابخانه‌های مشترک و ماژول‌های kernel |
| `/media` | نقطه mount برای رسانه‌های قابل حمل (USB, CD, ...) |
| `/mnt` | mount موقت فایل سیستم‌ها |
| `/opt` | بسته‌های نرم‌افزاری اضافی |
| `/sbin` | باینری‌های ضروری سیستم (grub, fdisk, ...) |
| `/srv` | داده سرویس‌های ارائه شده |
| `/tmp` | فایل‌های موقت (گاهی در هر بوت پاک می‌شود) |
| `/usr` | سلسله‌مراتب ثانویه |
| `/var` | داده‌های متغیر (لاگ‌ها، ...) |
| `/root` | دایرکتوری خانگی کاربر root |
| `/proc` | پردازش‌های در حال اجرا (فقط در RAM) |

---

## حافظه Swap

### توزیع‌های مختلف:

| توزیع | نوع Swap | مسیر |
|-------|---------|------|
| **Debian** | پارتیشن | `/dev/sda2` |
| **Ubuntu** | فایل | `/swapfile` |
| **Fedora** | zram (فشرده در RAM) | `/dev/zram0` |

### دستورات Swap:

```bash
# نمایش حافظه (با واحد قابل خواندن)
free -h

# نمایش اطلاعات swap
swapon

# نمایش همه swap
swapon --show
```

---

## ابزارهای پارتیشن‌بندی

### fdisk:

```bash
# باز کردن دیسک
fdisk /dev/sda

# نمایش پارتیشن‌ها
p
```

### parted:

```bash
# نمایش پارتیشن‌ها
parted /dev/sda print
```

---

## GRUB2 Bootloader

### نام‌گذاری پارتیشن‌ها:

GRUB از سبک لینوکس برای شماره‌گذاری استفاده می‌کند:

- اولین پارتیشن دیسک اول: `(hd0,1)`
- پارتیشن DOS: `(hd0,msdos1)`

### دستورات مهم GRUB:

| دستور | توضیحات |
|-------|---------|
| `menuentry` | تعریف ورودی منوی جدید |
| `set root` | تعیین root که `/boot` در آن قرار دارد (مثال: `hd0,2`) |
| `linux` | مسیر kernel لینوکس در `/boot` (سیستم‌های BIOS) |
| `linuxefi` | مسیر kernel برای UEFI |
| `initrd` | تصویر initramfs برای BIOS |
| `initrdefi` | تصویر initramfs برای UEFI |

---

## بررسی کتابخانه‌های برنامه

### دستور ldd:

تشخیص اینکه برنامه به صورت پویا (dynamic) یا ایستا (static) لینک شده:

```bash
# برنامه استاتیک
ldd /usr/sbin/ldconfig
# خروجی: not a dynamic executable

# برنامه دینامیک
ldd /bin/ls
# خروجی:
# linux-vdso.so.1
# libselinux.so.1
# libcap.so.2 => /lib64/libcap.so.2
# libc.so.6 => /lib64/libc.so.6
# ...
```

---

## دستور file

تشخیص نوع فایل:

```bash
file /usr/bin/ls
```

**خروجی:**
/usr/bin/ls: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV),
dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2,
BuildID[sha1]=070cnc817a91e4446dd993b3b49ad5a491718


### توضیح خروجی:

- **ELF**: Executable and Linkable Format (فرمت اجرایی 64 بیتی)
- **LSB**: Little-Endian Byte Order (استفاده در پردازنده‌های x86-64)
- **PIE**: Position Independent Executable (قابلیت بارگذاری در هر نقطه حافظه - امنیت ASLR)
- **Dynamically linked**: وابسته به کتابخانه‌های خارجی
- **Statically linked**: تمام کد درون فایل اجرایی
- **Interpreter**: کتابخانه پیوندگر دینامیک

---

## مدیریت بسته در Debian/Ubuntu

### انواع مخازن (Repositories)

#### 1️⃣ مخازن Ubuntu:

| مخزن | توضیحات |
|------|---------|
| **main** | نرم‌افزار رایگان و متن‌باز رسمی (FOSS) - نگهداری توسط توسعه‌دهندگان Ubuntu |
| **restricted** | درایورهای اختصاصی (مثل Nvidia) برای سازگاری سخت‌افزار |
| **universe** | نرم‌افزار متن‌باز نگهداری شده توسط جامعه - بدون پشتیبانی رسمی |
| **multiverse** | نرم‌افزار با مشکلات قانونی یا لایسنس (codec، ابزارهای رمزنگاری) |

#### 2️⃣ نرم‌افزار آزاد و غیرآزاد (Debian):

| بخش | توضیحات |
|-----|---------|
| **free (main)** | نرم‌افزار متن‌باز مطابق با راهنمای نرم‌افزار آزاد Debian (DFSG) |
| **non-free** | نرم‌افزار کاملاً متن‌باز نیست (اختصاصی) |
| **contrib** | نرم‌افزار متن‌باز وابسته به اجزای غیرآزاد |

#### 3️⃣ مخازن Kali Linux:

| مخزن | توضیحات |
|------|---------|
| **kali (stable)** | بسته‌های تست شده Debian و ابزارهای امنیتی Kali |
| **kali-rolling** | آخرین به‌روزرسانی‌ها و وصله‌های امنیتی |
| **contrib** | بسته‌های متن‌باز با وابستگی غیرآزاد |
| **non-free** | نرم‌افزار اختصاصی (درایور Wi-Fi، گرافیک، ابزارهای هک) |

---

## دستورات APT

### مدیریت بسته‌ها:

```bash
# به‌روزرسانی لیست بسته‌ها
sudo apt update

# نصب بسته (شبیه‌سازی)
sudo apt install -s tmux

# فقط دانلود بسته (بدون نصب)
apt install --download-only tmux

# دانلود فایل .deb
apt download tmux

# حذف بسته
apt remove tmux

# حذف بسته‌های اضافی
apt autoremove

# جستجوی بسته
apt-cache search vlc

# ارتقای بسته‌ها
apt upgrade

# ارتقای کامل سیستم
apt dist-upgrade

# تعمیر وابستگی‌های شکسته
apt install -f
```

### دستورات اضافی APT:

| دستور | کاربرد |
|-------|--------|
| `autoclean` | پاک کردن فایل‌های قدیمی cache |
| `check` | بررسی وابستگی‌های شکسته |
| `clean` | پاک کردن کامل cache |
| `dist-upgrade` | ارتقا هوشمند با مدیریت وابستگی |
| `source` | دانلود کد منبع بسته |

---

## Bash Shell

### گزینه‌های اجرای Bash:

```bash
# اجرای دستور در shell جدید
bash -c 'echo "Hello"'

# شروع shell تعاملی
bash -i

# شروع به عنوان login shell
bash -l

# حالت محدود (restricted)
bash -r

# خواندن دستورات از stdin
echo "hello" | bash -s
```

---

## دستورات محیط Shell

### دستورات اصلی:

| دستور | کاربرد |
|-------|--------|
| `env` | نمایش متغیرهای محیطی |
| `export` | صادر کردن متغیر به زیرپردازش‌ها |
| `pwd` | نمایش مسیر فعلی |
| `set` | تنظیم گزینه‌های shell |
| `unset` | حذف متغیر |
| `type` | نمایش نوع دستور |
| `which` | مسیر فایل اجرایی دستور |
| `man` | راهنمای دستورات |
| `uname` | اطلاعات سیستم |
| `history` | تاریخچه دستورات |

### تفاوت دستورات جستجو:

```bash
# پیدا کردن تمام دایرکتوری‌های مرتبط
whereis command

# نمایش اولین دستور قابل اجرا در PATH
which command

# توضیح مختصر دستور
whatis command
```

---

## متغیرهای محیطی Shell

| متغیر | توضیحات |
|-------|---------|
| `USER` | نام کاربر وارد شده |
| `PATH` | لیست دایرکتوری‌های جستجوی دستورات (جداشده با `:`) |
| `EDITOR` | ویرایشگر پیش‌فرض |
| `HISTFILE` | مسیر ذخیره تاریخچه bash |
| `HOSTNAME` | نام میزبان سیستم |
| `PS1` | prompt خط فرمان |
| `UID` | شناسه عددی کاربر |
| `HOME` | دایرکتوری خانگی کاربر |
| `PWD` | دایرکتوری کاری فعلی |
| `SHELL` | نام shell فعلی |
| `$` | شناسه پردازش فعلی (PID) |
| `PPID` | شناسه پردازش والد |
| `?` | کد خروج آخرین دستور |

---

## کار با تاریخچه دستورات

### میانبرهای صفحه‌کلید:

| میانبر | عملکرد |
|--------|---------|
| `↑` / `↓` | حرکت در تاریخچه |
| `Ctrl+R` | جستجوی معکوس |
| `Ctrl+O` | اجرای دستور پیداشده با `Ctrl+R` |

### دستورات تاریخچه:

```bash
# اجرای آخرین دستور
!!

# اجرای دستور شماره 10
!10

# جستجوی معکوس برای متن و اجرای اولین یافته
!text

# نمایش تاریخچه
history

# پاک کردن تاریخچه
history -c
```

---

## تگ‌های مرتبط

#lpic-1 #linux-basics #system-boot #package-management #bash #shell #hardware #firmware #systemd #debian #ubuntu

---

## منابع یادگیری بیشتر

- [[LPIC-1 Exam Guide]]
- [[Linux System Administration]]
- [[Bash Scripting]]
- [[Systemd Deep Dive]]
- [[Package Management Comparison]]