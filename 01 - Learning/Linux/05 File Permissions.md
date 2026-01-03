 # مجوزهای فایل در لینوکس (File Permissions)

#linux #permissions #chmod #security #file-management #lpic-1

---

## مقدمه

سیستم مجوزهای لینوکس مکانیزمی برای کنترل دسترسی به فایل‌ها و دایرکتوری‌ها است. این سیستم تعیین می‌کند چه کسی می‌تواند فایل را بخواند، تغییر دهد یا اجرا کند.

---

## سه نوع مجوز اصلی

### انواع دسترسی‌ها:

| نماد | نام | توضیح |
|------|-----|-------|
| `r` | Read | خواندن محتوای فایل یا لیست فایل‌های دایرکتوری |
| `w` | Write | ویرایش، حذف یا تغییر نام فایل/دایرکتوری |
| `x` | Execute | اجرای فایل یا ورود به دایرکتوری (`cd`) |

---

## سه سطح کنترل دسترسی

هر مجوز (`rwx`) در سه سطح قابل تنظیم است:

| نماد | نام | توضیح |
|------|-----|-------|
| `u` | User | مالک فایل (خودتان) |
| `g` | Group | گروه مالک (افرادی در همان گروه) |
| `o` | Other | سایر کاربران سیستم |
| `a` | All | همه (مخفف `ugo`) |

---

## ساختار نمایش مجوزها

```bash
ls -l filename
```

**خروجی نمونه:**
-rwxrwxrwx 2 gokkayra gokkayra 18 Jan 2 18:52 Lpic.txt



**نوع فایل:**
- `-` : فایل معمولی
- `d` : دایرکتوری
- `l` : Symbolic Link
- `b` : Block Device
- `c` : Character Device
- `p` : Named Pipe
- `s` : Socket

---

## دستور `chmod` (تغییر مجوزها)

### روش نمادی (Symbolic Mode)

#### ساختار دستور:

```bash
chmod [ugoa][+-=][rwx] filename
```

**عملگرها:**
- `+` : اضافه کردن مجوز
- `-` : حذف مجوز
- `=` : تنظیم دقیق مجوز (جایگزینی)

---

## مثال‌های عملی با روش نمادی

### مثال 1: حذف مجوز نوشتن از گروه

```bash
ls -l Lpic.txt
-rw-rw-r-- 2 gokkayra gokkayra 18 Jan 2 18:52 Lpic.txt

chmod g-w Lpic.txt

ls -l Lpic.txt
-rw-r--r-- 2 gokkayra gokkayra 18 Jan 2 18:52 Lpic.txt
```

**توضیح:**
- `g-w` : حذف مجوز Write از Group
- `rw-` → `r--`

---

### مثال 2: حذف مجوز خواندن از همه

```bash
chmod a-r Lpic.txt

ls -l Lpic.txt
--w------- 2 gokkayra gokkayra 18 Jan 2 18:52 Lpic.txt
```

**توضیح:**
- `a-r` : حذف مجوز Read از All (همه سطوح)
- فایل دیگر قابل خواندن نیست

---

### مثال 3: حذف تمام مجوزها

```bash
chmod u-w Lpic.txt

ls -l Lpic.txt
---------- 2 gokkayra gokkayra 18 Jan 2 18:52 Lpic.txt
```

**پیامدها:**

```bash
# تلاش برای حذف
rm Lpic.txt
rm: remove write-protected regular file 'Lpic.txt'? n

# تلاش برای خواندن
cat Lpic.txt
cat: Lpic.txt: Permission denied
```

---

### مثال 4: اضافه کردن مجوزها

```bash
# اضافه کردن Read و Write به User
chmod u+rw Lpic.txt

ls -l Lpic.txt
-rw------- 2 gokkayra gokkayra 18 Jan 2 18:52 Lpic.txt

# اضافه کردن Read و Write به Group
chmod g+rw Lpic.txt

ls -l Lpic.txt
-rw-rw---- 2 gokkayra gokkayra 18 Jan 2 18:52 Lpic.txt

# اضافه کردن Read به Others
chmod o+r Lpic.txt

ls -l Lpic.txt
-rw-rw-r-- 2 gokkayra gokkayra 18 Jan 2 18:52 Lpic.txt
```

---

### مثال 5: مجوز اجرا در دایرکتوری‌ها

```bash
ls -l
drwxr-xr-x 2 gokkayra gokkayra 6 Mar 2 11:33 Music
```

**نکته مهم:**
- مجوز `x` در دایرکتوری = توانایی `cd` کردن به آن
- **بدون** `x` نمی‌توانید وارد دایرکتوری شوید

```bash
# حذف مجوز Execute از همه
chmod a-x Music

ls -ltr
drw-r--r-- 2 gokkayra gokkayra 4.0K Dec 25 10:48 Music

# تلاش برای ورود
cd Music
cd: permission denied: Music
```

---

## روش عددی (Numeric Mode)

### جدول مجوزهای عددی

| عدد | مجوزها | نماد | محاسبه |
|-----|--------|------|---------|
| `0` | هیچ | `---` | $0+0+0$ |
| `1` | Execute | `--x` | $0+0+1$ |
| `2` | Write | `-w-` | $0+2+0$ |
| `3` | Write + Execute | `-wx` | $0+2+1$ |
| `4` | Read | `r--` | $4+0+0$ |
| `5` | Read + Execute | `r-x` | $4+0+1$ |
| `6` | Read + Write | `rw-` | $4+2+0$ |
| `7` | Read + Write + Execute | `rwx` | $4+2+1$ |

### فرمول محاسبه:

$$\text{Permission} = (4 \times r) + (2 \times w) + (1 \times x)$$

---

## مثال‌های روش عددی

### ساختار سه‌رقمی:

chmod ABC filename


- **A**: مجوزهای User
- **B**: مجوزهای Group  
- **C**: مجوزهای Other

### مثال‌های کاربردی:

```bash
# همه بتوانند فقط بخوانند
chmod 444 file.txt
# معادل: -r--r--r--

# مالک همه کار، گروه خواندن و اجرا، سایرین فقط خواندن
chmod 754 script.sh
# معادل: -rwxr-xr--

# مالک همه کار، گروه خواندن و نوشتن، سایرین هیچ
chmod 760 document.txt
# معادل: -rwxrw----

# مجوز استاندارد فایل
chmod 644 file.txt
# معادل: -rw-r--r--

# مجوز استاندارد دایرکتوری
chmod 755 directory/
# معادل: drwxr-xr-x

# مجوز امنیتی بالا (فقط مالک)
chmod 700 private_key
# معادل: -rwx------

# فایل اجرایی عمومی
chmod 755 program
# معادل: -rwxr-xr-x
```

---

## جدول تبدیل نمادی به عددی

| نمادی | عددی | توضیح |
|-------|------|-------|
| `chmod a+r` | `chmod 444` | همه بخوانند |
| `chmod u+rwx` | `chmod 700` | فقط مالک همه کار |
| `chmod ug+rw` | `chmod 660` | مالک و گروه بخوانند و بنویسند |
| `chmod a+rx` | `chmod 555` | همه بخوانند و اجرا کنند |
| `chmod u+rwx,go+rx` | `chmod 755` | مالک همه، سایرین خواندن و اجرا |

---

## تفاوت مجوزها در فایل و دایرکتوری

| مجوز | فایل | دایرکتوری |
|------|------|-----------|
| `r` | خواندن محتوا | لیست کردن محتویات (`ls`) |
| `w` | تغییر محتوا | ایجاد/حذف فایل‌ها درون آن |
| `x` | اجرای فایل | ورود به دایرکتوری (`cd`) |

### مثال دایرکتوری:

```bash
# دایرکتوری با مجوز خواندن ولی بدون اجرا
chmod 644 mydir/
# می‌توانید: ls mydir/
# نمی‌توانید: cd mydir/

# دایرکتوری با مجوز اجرا ولی بدون خواندن
chmod 711 mydir/
# می‌توانید: cd mydir/
# نمی‌توانید: ls mydir/
```

---

## دستورات مرتبط

### مشاهده مجوزها:

```bash
# روش استاندارد
ls -l filename

# با جزئیات بیشتر
ls -lh filename

# شامل فایل‌های مخفی
ls -la

# فقط مجوزهای دایرکتوری (نه محتویات)
ls -ld directory/

# نمایش عددی
stat -c "%a %n" filename
```

### تغییر مالکیت:

```bash
# تغییر مالک
chown newuser filename

# تغییر مالک و گروه
chown newuser:newgroup filename

# تغییر فقط گروه
chgrp newgroup filename

# بازگشتی (Recursive)
chown -R user:group directory/
```

---

## مثال‌های پیشرفته

### تنظیم مجوزهای امنیتی:

```bash
# کلید SSH خصوصی
chmod 600 ~/.ssh/id_rsa
# -rw-------

# دایرکتوری .ssh
chmod 700 ~/.ssh/
# drwx------

# فایل پیکربندی وب
chmod 640 /etc/apache2/apache2.conf
# -rw-r-----

# اسکریپت قابل اجرا
chmod 755 /usr/local/bin/myscript.sh
# -rwxr-xr-x
```

### عملیات دسته‌جمعی:

```bash
# تمام فایل‌های .sh قابل اجرا شوند
chmod +x *.sh

# همه فایل‌ها فقط خواندنی
chmod 444 *

# تمام دایرکتوری‌ها بازگشتی
find . -type d -exec chmod 755 {} \;

# تمام فایل‌ها بازگشتی
find . -type f -exec chmod 644 {} \;
```

---

## نکات امنیتی مهم

### ⚠️ خطرات رایج:

```bash
# خطرناک! همه می‌توانند تغییر دهند
chmod 777 file.txt
# -rwxrwxrwx

# خطرناک! تمام سیستم
chmod -R 777 /
# هرگز این کار را نکنید!
```

### ✅ بهترین شیوه‌ها:

```bash
# فایل‌های عادی
chmod 644 file.txt

# دایرکتوری‌های عادی
chmod 755 directory/

# فایل‌های خصوصی
chmod 600 private_file

# فایل‌های اجرایی
chmod 755 script.sh

# کلیدهای SSH
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
chmod 700 ~/.ssh/
```

---

## تمرین‌های عملی

```bash
# 1. ایجاد فایل تست
touch testfile.txt

# 2. بررسی مجوز پیش‌فرض
ls -l testfile.txt

# 3. حذف تمام مجوزها
chmod 000 testfile.txt

# 4. اضافه کردن مجوز به صورت تدریجی
chmod u+r testfile.txt    # مالک بخواند
chmod u+w testfile.txt    # مالک بنویسد
chmod g+r testfile.txt    # گروه بخواند
chmod o+r testfile.txt    # سایرین بخوانند

# 5. بررسی نهایی
ls -l testfile.txt
# باید: -rw-r--r--

# 6. روش عددی
chmod 644 testfile.txt

# 7. تست دایرکتوری
mkdir testdir
chmod 755 testdir/
```

---

## خطاهای رایج و راه‌حل

### خطا 1: Permission Denied

```bash
bash: ./script.sh: Permission denied

# راه‌حل: اضافه کردن مجوز اجرا
chmod +x script.sh
```

### خطا 2: Cannot Remove File

```bash
rm: cannot remove 'file': Permission denied

# راه‌حل: بررسی مجوز دایرکتوری والد
ls -ld parent_directory/
chmod u+w parent_directory/
```

### خطا 3: Cannot Enter Directory

```bash
cd: permission denied: mydir

# راه‌حل: اضافه کردن مجوز Execute
chmod u+x mydir/
```

---

## منابع مرتبط

- [[Linux User and Group Management]]
- [[Advanced File Permissions (ACL)]]
- [[Linux Security Best Practices]]
- [[Special Permissions (SUID, SGID, Sticky Bit)]]

---

#permissions #chmod #linux-security #access-control #lpic-1 #file-system