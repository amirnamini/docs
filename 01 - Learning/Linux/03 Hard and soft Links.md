 # لینک‌های نرم و سخت در لینوکس (Soft & Hard Links)

#linux #filesystem #links #inode #lpic-1 #file-management

---

## مقدمه

در سیستم‌عامل لینوکس، لینک‌ها (Links) راهی برای ایجاد ارجاع به فایل‌ها هستند. دو نوع لینک وجود دارد:
- **Soft Link** (Symbolic Link): میانبری به فایل اصلی
- **Hard Link**: ارجاع مستقیم به Inode فایل

---

## مفهوم Inode

### Inode چیست؟

**Inode** (Index Node) یک ساختار داده در سیستم فایل است که اطلاعات متادیتای فایل را ذخیره می‌کند.

### اطلاعات ذخیره‌شده در Inode:

- اندازه فایل (File size)
- مالک فایل (Owner - UID/GID)
- مجوزهای دسترسی (Permissions)
- زمان‌های دسترسی (Timestamps):
  - **atime**: آخرین زمان دسترسی
  - **mtime**: آخرین زمان تغییر محتوا
  - **ctime**: آخرین زمان تغییر متادیتا
- تعداد لینک‌های سخت (Hard link count)
- آدرس بلوک‌های داده روی دیسک

> ⚠️ **نکته مهم**: Inode نام فایل را ذخیره نمی‌کند! نام فایل در دایرکتوری والد نگهداری می‌شود.

### مشاهده اطلاعات Inode:

```bash
# نمایش شماره Inode
ls -i filename

# نمایش کامل با Inode
ls -li

# اطلاعات دقیق Inode
stat filename
```

---

## Soft Link (Symbolic Link)

### تعریف

لینک نرم یک **میانبر** (Shortcut) به فایل یا دایرکتوری اصلی است. مانند Shortcut در ویندوز عمل می‌کند.

### ویژگی‌های Soft Link:

- Inode مستقل دارد (متفاوت از فایل اصلی)
- در صورت حذف فایل اصلی، لینک **شکسته** (Broken) می‌شود
- می‌تواند به فایل‌ها در پارتیشن‌های مختلف اشاره کند
- می‌تواند به دایرکتوری اشاره کند
- اندازه آن برابر طول مسیر فایل اصلی است

### ساخت Soft Link:

```bash
# ساختار دستور
ln -s [target] [link_name]

# مثال عملی
ln -s /home/gokkayra/hulk /tmp/hulk
```

---

## مثال کاربردی Soft Link

### مرحله 1: ایجاد فایل اصلی

```bash
cd ~
echo "Hulk is super hero" > hulk
```

### مرحله 2: ایجاد Soft Link

```bash
cd /tmp
ln -s /home/gokkayra/hulk hulk
```

### مرحله 3: بررسی محتوا

```bash
cat hulk
# خروجی: Hulk is super hero
```

### مرحله 4: مشاهده جزئیات

```bash
ls -ltri
```

**خروجی نمونه:**
inode_number1  -rw-r--r-- 1 gokkayra users 20 Jan 02 10:30 /home/gokkayra/hulk
inode_number2  lrwxrwxrwx 1 gokkayra users 20 Jan 02 10:35 /tmp/hulk -> /home/gokkayra/hulk


**توضیحات خروجی:**
- `l` در ابتدای مجوزها → نشان‌دهنده Soft Link
- `->` نشان می‌دهد لینک به کجا اشاره دارد
- شماره Inode دو فایل **متفاوت** است

### مرحله 5: حذف فایل اصلی

```bash
rm ~/hulk
ls -ltri /tmp/hulk
```

**نتیجه:**
lrwxrwxrwx 1 gokkayra users 20 Jan 02 10:35 /tmp/hulk -> /home/gokkayra/hulk


- لینک همچنان وجود دارد اما **شکسته** است (Broken Link)
- رنگ لینک معمولاً قرمز یا چشمک‌زن نمایش داده می‌شود
- دسترسی به محتوا ممکن نیست:

```bash
cat /tmp/hulk
# خروجی: cat: /tmp/hulk: No such file or directory
```

---

## Hard Link

### تعریف

Hard Link یک **نام دیگر** برای همان فایل است. هر دو نام به یک Inode اشاره می‌کنند.

### ویژگی‌های Hard Link:

- شماره Inode یکسان با فایل اصلی
- در صورت حذف یکی، دیگری همچنان کار می‌کند
- تنها در یک پارتیشن قابل ایجاد است
- نمی‌تواند به دایرکتوری اشاره کند
- تعداد Hard Link‌ها در Inode ثبت می‌شود

### ساخت Hard Link:

```bash
# ساختار دستور
ln [target] [link_name]

# مثال عملی
ln /home/gokkayra/hulk /tmp/hulk_hard
```

---

## مثال کاربردی Hard Link

### مرحله 1: ایجاد فایل و Hard Link

```bash
cd ~
echo "Hulk is super hero" > hulk

# ایجاد Hard Link
ln /home/gokkayra/hulk /tmp/hulk_hard
```

### مرحله 2: بررسی Inode

```bash
ls -li ~/hulk
ls -li /tmp/hulk_hard
```

**خروجی نمونه:**
12345678 -rw-r--r-- 2 gokkayra users 20 Jan 02 10:40 /home/gokkayra/hulk
12345678 -rw-r--r-- 2 gokkayra users 20 Jan 02 10:40 /tmp/hulk_hard


**نکات:**
- شماره Inode هر دو فایل **یکسان** است (12345678)
- عدد `2` بعد از مجوزها → تعداد Hard Link‌ها
- هر دو فایل معادل یکدیگر هستند

### مرحله 3: تست حذف

```bash
# حذف فایل اصلی
rm ~/hulk

# بررسی Hard Link
cat /tmp/hulk_hard
# خروجی: Hulk is super hero
```

**نتیجه:**
- محتوا همچنان قابل دسترسی است
- Hard Link به صورت مستقل کار می‌کند
- داده‌ها تا زمانی که آخرین Hard Link حذف شود، باقی می‌مانند

---

## جدول مقایسه Soft Link و Hard Link

| ویژگی | Soft Link | Hard Link |
|-------|-----------|-----------|
| **شماره Inode** | متفاوت از اصل | یکسان با اصل |
| **حذف فایل اصلی** | لینک می‌شکند | همچنان کار می‌کند |
| **پارتیشن‌های مختلف** | ✅ امکان‌پذیر | ❌ غیرممکن |
| **لینک به دایرکتوری** | ✅ امکان‌پذیر | ❌ غیرممکن |
| **نماد در ls** | `l` و `->` | `-` معمولی |
| **اندازه فایل** | طول مسیر | اندازه واقعی |
| **دستور ایجاد** | `ln -s` | `ln` |

---

## دستورات کاربردی

### نمایش اطلاعات فایل

```bash
# نمایش با Inode
ls -li filename

# نمایش با Inode به صورت جزئی
ls -ltri

# اطلاعات کامل Inode
stat filename

# پیدا کردن تمام Hard Link‌های یک فایل
find / -inum [inode_number] 2>/dev/null
```

### مدیریت لینک‌ها

```bash
# ایجاد Soft Link
ln -s /path/to/original /path/to/link

# ایجاد Hard Link
ln /path/to/original /path/to/link

# حذف لینک (مثل فایل معمولی)
rm link_name

# بررسی لینک شکسته
find /path -xtype l

# پیدا کردن تمام Soft Link‌ها
find /path -type l
```

---

## کاربردهای عملی

### 1. مدیریت نسخه‌های نرم‌افزار

```bash
# نسخه‌های مختلف Python
ln -s /usr/bin/python3.9 /usr/bin/python
ln -s /usr/bin/python3.11 /usr/bin/python3
```

### 2. پشتیبان‌گیری فضا-کارآمد

```bash
# Hard Link برای ذخیره فضا
ln /data/original.db /backup/original.db
# فقط یک نسخه فیزیکی ذخیره می‌شود
```

### 3. دسترسی آسان به فایل‌های پیچیده

```bash
# میانبر به فایل پیکربندی
ln -s /etc/apache2/sites-available/mysite.conf ~/mysite.conf
```

---

## نکات مهم و اشکالات رایج

### ⚠️ خطاهای رایج:

```bash
# خطا: استفاده از مسیر نسبی
ln -s hulk /tmp/hulk
# ✅ صحیح: استفاده از مسیر مطلق
ln -s /home/gokkayra/hulk /tmp/hulk

# خطا: Hard Link به دایرکتوری
ln /home/user /tmp/user_link
# خروجی: ln: /home/user: hard link not allowed for directory

# خطا: Hard Link به پارتیشن دیگر
ln /home/file /mnt/other_partition/file
# خروجی: ln: failed to create hard link: Invalid cross-device link
```

### ✅ بهترین روش‌ها:

- برای Soft Link همیشه از مسیر مطلق استفاده کنید
- قبل از حذف فایل، Hard Link‌های آن را بررسی کنید
- از Hard Link برای پشتیبان‌گیری فضا-کارآمد استفاده کنید
- لینک‌های شکسته را به صورت دوره‌ای پاکسازی کنید

---

## تمرین‌های عملی

```bash
# 1. ایجاد فایل تست
echo "Test content" > original.txt

# 2. ایجاد Soft Link
ln -s $(pwd)/original.txt soft_link.txt

# 3. ایجاد Hard Link
ln original.txt hard_link.txt

# 4. بررسی Inode
ls -li original.txt soft_link.txt hard_link.txt

# 5. حذف فایل اصلی و بررسی نتیجه
rm original.txt
cat soft_link.txt  # خطا
cat hard_link.txt  # موفق

# 6. پیدا کردن لینک‌های شکسته
find . -type l ! -exec test -e {} \; -print
```

---

## منابع مرتبط

- [[Linux File System Structure]]
- [[Inode Deep Dive]]
- [[File Permissions and Ownership]]
- [[Bash File Operations]]

---

#file-system #inode #symbolic-link #hard-link #linux-basics #lpic-1