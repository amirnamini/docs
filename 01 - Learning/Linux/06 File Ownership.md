 # مالکیت فایل در لینوکس (File Ownership)

#linux #ownership #chown #chgrp #file-management #security #lpic-1

---

## مقدمه

مالکیت فایل (File Ownership) در لینوکس مشخص می‌کند چه کاربر و گروهی مالک یک فایل یا دایرکتوری هستند. این مفهوم با [[Linux File Permissions|مجوزهای فایل]] کار می‌کند تا کنترل دسترسی کامل را فراهم کند.

---

## سه مالک هر فایل یا دایرکتوری

هر فایل یا دایرکتوری در لینوکس دو مالک دارد:

| مالک | نام انگلیسی | توضیح |
|------|-------------|-------|
| **کاربر** | User | فردی که فایل را ایجاد کرده است |
| **گروه** | Group | گروهی که فایل به آن تعلق دارد |

### نمایش مالکیت:

```bash
ls -l filename
```

**خروجی نمونه:**
-rw-rw-r-- 1 gokkayra gokkayra 18 Jan 2 19:31 hulk
	       ──┬── ───┬───
			User     Group


---

## دستورات تغییر مالکیت

### دستور `chown` (Change Owner)

تغییر مالک (User) و/یا گروه (Group) فایل

#### ساختار دستور:

```bash
chown [OPTIONS] USER[:GROUP] FILE
```

#### انواع استفاده:

```bash
# تغییر فقط User
chown newuser filename

# تغییر User و Group همزمان
chown newuser:newgroup filename

# تغییر فقط Group (با دونقطه)
chown :newgroup filename

# تغییر بازگشتی (Recursive)
chown -R user:group directory/
```

---

### دستور `chgrp` (Change Group)

تغییر گروه مالک (Group) فایل

#### ساختار دستور:

```bash
chgrp [OPTIONS] GROUP FILE
```

#### انواع استفاده:

```bash
# تغییر گروه یک فایل
chgrp newgroup filename

# تغییر بازگشتی
chgrp -R newgroup directory/
```

---

## گزینه بازگشتی (Recursive) - پرکاربردترین گزینه

### `-R` یا `--recursive`

تغییر مالکیت تمام فایل‌ها و زیردایرکتوری‌ها به صورت آبشاری (Cascade)

```bash
# تغییر مالکیت کل دایرکتوری
chown -R user:group directory/

# مثال عملی
chown -R www-data:www-data /var/www/html/
```

**نکته:** این گزینه برای دایرکتوری‌های پروژه، وب‌سرور و بکاپ بسیار کاربردی است.

---

## مثال‌های عملی کامل

### وضعیت اولیه دایرکتوری:

```bash
ls -l
```

**خروجی:**
-rw-rw-r-- 1 gokkayra gokkayra 5181928 Dec 26 15:26 '2025-12-26 06-55-31.mkv'
drwxr-xr-x 7 gokkayra gokkayra    4096 Dec 25 16:02  awesome-dotfiles
-rw------- 1 gokkayra gokkayra      45 Dec 26 12:05  client_private.key
-rw-rw-r-- 1 gokkayra gokkayra 1174627 Dec 25 14:16  ctl.txt
drwxr-xr-x 2 gokkayra gokkayra    4096 Dec 25 10:48  Desktop
drwxr-xr-x 2 root     root        4096 Dec 25 19:52  hs
-rw-rw-r-- 2 gokkayra gokkayra      18 Jan  2 19:31  hulk
-rw-rw-r-- 2 gokkayra gokkayra    1032 Jan  3 12:38  Lpic.txt
drwxr-xr-x 2 gokkayra gokkayra    4096 Dec 25 10:48  Music
-rw-r--r-- 1 root     root           0 Dec 31 18:20  susan


---

### مثال 1: تغییر User با `chown`

```bash
# تغییر مالک فایل hulk به root
chown root hulk

ls -l hulk
-rw-rw-r-- 2 root gokkayra 18 Jan 2 19:31 hulk
```

**توضیح:**
- User تغییر کرد: `gokkayra` → `root`
- Group همچنان: `gokkayra`

---

### مثال 2: تغییر Group با `chgrp`

```bash
# تغییر گروه فایل hulk به root
chgrp root hulk

ls -l hulk
-rw-rw-r-- 2 root root 18 Jan 2 19:31 hulk
```

**توضیح:**
- User: `root` (از قبل)
- Group تغییر کرد: `gokkayra` → `root`

---

### مثال 3: تغییر همزمان User و Group با `chown`

```bash
# تغییر همزمان مالک و گروه
chown gokkayra:gokkayra hulk

ls -l hulk
-rw-rw-r-- 2 gokkayra gokkayra 18 Jan 2 19:31 hulk
```

**مزیت:** سریع‌تر از استفاده جداگانه `chown` و `chgrp`

---

### مثال 4: تغییر بازگشتی دایرکتوری

```bash
# ساختار دایرکتوری
mkdir -p project/{src,docs,config}
touch project/src/main.py
touch project/docs/README.md

# مالکیت اولیه (همه متعلق به gokkayra)
ls -lR project/

# تغییر مالکیت کل دایرکتوری به www-data
chown -R www-data:www-data project/

# بررسی نتیجه
ls -lR project/
drwxr-xr-x 5 www-data www-data 4096 Jan 3 13:00 project/
-rw-r--r-- 1 www-data www-data    0 Jan 3 13:00 main.py
-rw-r--r-- 1 www-data www-data    0 Jan 3 13:00 README.md
```

---

## نکته مهم امنیتی: حذف فایل‌های متعلق به root

### سناریو:

```bash
# فایل متعلق به root در دایرکتوری gokkayra
ls -l /home/gokkayra/
-rw-r--r-- 1 root root 0 Dec 31 18:20 susan
```

### چرا کاربر `gokkayra` می‌تواند فایل `susan` را حذف کند؟

**پاسخ:** چون مجوزهای دایرکتوری **والد** (`/home/gokkayra/`) اهمیت دارد، نه خود فایل!

```bash
ls -ld /home/gokkayra/
drwxr-x--- 15 gokkayra gokkayra 4096 Jan 3 13:00 /home/gokkayra/
```

**تحلیل:**
- دایرکتوری `/home/gokkayra/` متعلق به `gokkayra` است
- `gokkayra` مجوز `w` (Write) در دایرکتوری دارد
- مجوز Write در دایرکتوری = توانایی **حذف/ایجاد** فایل‌ها

```bash
# gokkayra می‌تواند فایل متعلق به root را حذف کند
rm /home/gokkayra/susan
# موفقیت‌آمیز!
```

---

## جدول مقایسه `chown` و `chgrp`

| ویژگی | `chown` | `chgrp` |
|-------|---------|---------|
| تغییر User | ✅ بله | ❌ خیر |
| تغییر Group | ✅ بله | ✅ بله |
| سینتکس همزمان | `user:group` | فقط `group` |
| گزینه Recursive | `-R` | `-R` |
| کاربرد | همه‌کاره | تخصصی برای گروه |

---

## مثال‌های کاربردی پیشرفته

### 1. تغییر مالکیت فایل‌های وب‌سرور

```bash
# Apache/Nginx
chown -R www-data:www-data /var/www/html/

# با حفظ مجوزها
chown -R www-data:www-data /var/www/html/
chmod -R 755 /var/www/html/
```

---

### 2. تغییر مالکیت فقط فایل‌های خاص

```bash
# تمام فایل‌های .sh
find /home/user/scripts/ -name "*.sh" -exec chown root:root {} \;

# تمام دایرکتوری‌ها
find /project/ -type d -exec chown www-data:www-data {} \;

# تمام فایل‌ها
find /project/ -type f -exec chown www-data:www-data {} \;
```

---

### 3. تغییر مالکیت با حفظ Symbolic Links

```bash
# پیش‌فرض: لینک‌ها را دنبال نمی‌کند
chown -R user:group directory/

# دنبال کردن لینک‌ها
chown -RL user:group directory/

# عدم دنبال کردن (پیش‌فرض)
chown -RP user:group directory/
```

---

### 4. کپی مالکیت از فایل دیگر

```bash
# کپی مالکیت از file1 به file2
chown --reference=file1 file2

# مثال عملی
ls -l original.txt
-rw-r--r-- 1 admin developers 1024 Jan 3 10:00 original.txt

chown --reference=original.txt copy.txt

ls -l copy.txt
-rw-r--r-- 1 admin developers 2048 Jan 3 11:00 copy.txt
```

---

## گزینه‌های مفید `chown`

| گزینه | توضیح | مثال |
|-------|-------|-------|
| `-R` | بازگشتی (Recursive) | `chown -R user:group dir/` |
| `-v` | نمایش گزارش (Verbose) | `chown -v user file` |
| `-c` | فقط نمایش تغییرات | `chown -c user file` |
| `--reference` | کپی از فایل دیگر | `chown --reference=f1 f2` |
| `-h` | تغییر خود Symlink | `chown -h user link` |
| `--from` | فقط اگر مالک فعلی مطابق باشد | `chown --from=olduser newuser file` |

---

## مثال‌های عملی با گزینه‌ها

### استفاده از `-v` (Verbose):

```bash
chown -v gokkayra:gokkayra hulk
changed ownership of 'hulk' from root:root to gokkayra:gokkayra
```

---

### استفاده از `-c` (Changes Only):

```bash
# تغییر نمی‌کند، خروجی ندارد
chown -c gokkayra:gokkayra hulk

# تغییر می‌کند، خروجی دارد
chown -c root:root hulk
changed ownership of 'hulk' from gokkayra:gokkayra to root:root
```

---

### استفاده از `--from` (Conditional):

```bash
# فقط اگر مالک فعلی gokkayra باشد
chown --from=gokkayra root:root hulk

# اگر مالک فعلی gokkayra نباشد، تغییری نمی‌کند
chown --from=gokkayra root:root susan
chown: changing ownership of 'susan': Operation not permitted
```

---

## دسترسی‌های لازم برای تغییر مالکیت

### چه کسانی می‌توانند مالکیت تغییر دهند؟

| کاربر | توانایی تغییر User | توانایی تغییر Group |
|-------|-------------------|-------------------|
| **root** | ✅ همیشه | ✅ همیشه |
| **مالک فایل** | ❌ خیر | ✅ بله (فقط به گروه‌های خودش) |
| **کاربر عادی** | ❌ خیر | ❌ خیر |

### مثال:

```bash
# کاربر gokkayra (غیر root)
chown root hulk
chown: changing ownership of 'hulk': Operation not permitted

# با sudo
sudo chown root hulk
# موفقیت‌آمیز
```

---

## تفاوت مالکیت در حذف فایل

### قانون کلی:
> **حذف فایل به مجوزهای دایرکتوری والد بستگی دارد، نه خود فایل**

### مثال توضیحی:

```bash
# دایرکتوری با مجوز Write برای gokkayra
ls -ld /home/gokkayra/
drwxr-x--- 15 gokkayra gokkayra 4096 Jan 3 13:00 /home/gokkayra/

# فایل متعلق به root
ls -l /home/gokkayra/rootfile
-rw-r--r-- 1 root root 0 Jan 3 13:00 rootfile

# gokkayra می‌تواند حذف کند
rm /home/gokkayra/rootfile
# موفق ✅
```

### مقایسه:

```bash
# دایرکتوری بدون مجوز Write
ls -ld /root/
drwx------ 10 root root 4096 Jan 3 13:00 /root/

# فایل متعلق به gokkayra
ls -l /root/myfile
-rw-rw-rw- 1 gokkayra gokkayra 0 Jan 3 13:00 myfile

# gokkayra نمی‌تواند حذف کند
rm /root/myfile
rm: cannot remove '/root/myfile': Permission denied
# ناموفق ❌
```

---

## سناریوهای عملی رایج

### 1. انتقال مالکیت پروژه به توسعه‌دهنده جدید

```bash
# پروژه قدیمی متعلق به developer1
ls -l /var/www/project/
drwxr-xr-x 10 developer1 devteam 4096 Jan 1 10:00 project/

# انتقال به developer2
sudo chown -R developer2:devteam /var/www/project/

# بررسی
ls -l /var/www/project/
drwxr-xr-x 10 developer2 devteam 4096 Jan 1 10:00 project/
```

---

### 2. رفع مشکل مجوز پس از کپی با `cp`

```bash
# کپی فایل از root
sudo cp /root/config.conf /home/user/

ls -l /home/user/config.conf
-rw-r--r-- 1 root root 1024 Jan 3 13:00 config.conf

# تغییر مالکیت به کاربر
sudo chown user:user /home/user/config.conf

ls -l /home/user/config.conf
-rw-r--r-- 1 user user 1024 Jan 3 13:00 config.conf
```

---

### 3. تنظیم مالکیت دایرکتوری اشتراکی

```bash
# ایجاد دایرکتوری مشترک
sudo mkdir /shared
sudo chown :developers /shared
sudo chmod 775 /shared

ls -ld /shared
drwxrwxr-x 2 root developers 4096 Jan 3 13:00 /shared
```

---

## خطاهای رایج و راه‌حل

### خطا 1: Operation Not Permitted

```bash
chown newuser file
chown: changing ownership of 'file': Operation not permitted
```

**علت:** کاربر عادی نمی‌تواند User را تغییر دهد

**راه‌حل:**
```bash
sudo chown newuser file
```

---

### خطا 2: Invalid User/Group

```bash
chown nonexistentuser file
chown: invalid user: 'nonexistentuser'
```

**راه‌حل:** بررسی وجود کاربر
```bash
# لیست کاربران
cat /etc/passwd | grep username

# لیست گروه‌ها
cat /etc/group | grep groupname
```

---

### خطا 3: Cannot Access

```bash
chown user /path/to/file
chown: cannot access '/path/to/file': No such file or directory
```

**راه‌حل:** بررسی مسیر فایل
```bash
ls -l /path/to/file
file /path/to/file
```

---

## دستورات مرتبط و مکمل

### مشاهده مالکیت:

```bash
# روش استاندارد
ls -l filename

# نمایش User ID و Group ID
ls -n filename

# نمایش کامل با شماره Inode
ls -li filename

# اطلاعات کامل فایل
stat filename
```

### بررسی گروه‌های کاربر:

```bash
# گروه‌های کاربر فعلی
groups

# گروه‌های کاربر خاص
groups username

# اطلاعات کامل کاربر
id username
```

---

## نکات امنیتی مهم

### ⚠️ خطرات رایج:

```bash
# خطرناک! تغییر مالکیت کل سیستم
sudo chown -R user:user /
# هرگز این کار را نکنید!

# خطرناک! تغییر مالکیت فایل‌های سیستمی
sudo chown user /etc/passwd
# سیستم از کار می‌افتد
```

### ✅ بهترین شیوه‌ها:

```bash
# همیشه مسیر را دوبار چک کنید
pwd
ls -ld target_directory/
sudo chown -R user:group target_directory/

# استفاده از Verbose برای کنترل
sudo chown -Rv user:group directory/

# بکاپ قبل از تغییرات مهم
sudo tar -czf backup.tar.gz /path/to/important/
```

---

## تمرین‌های عملی

```bash
# 1. ایجاد ساختار تست
mkdir -p /tmp/ownership_test/{project1,project2}
touch /tmp/ownership_test/project1/file1.txt
touch /tmp/ownership_test/project2/file2.txt

# 2. بررسی مالکیت اولیه
ls -lR /tmp/ownership_test/

# 3. تغییر مالک project1
sudo chown -R www-data:www-data /tmp/ownership_test/project1/

# 4. تغییر فقط گروه project2
sudo chgrp -R developers /tmp/ownership_test/project2/

# 5. بررسی نهایی
ls -lR /tmp/ownership_test/

# 6. تست حذف فایل
# آیا می‌توانید فایل متعلق به root را حذف کنید؟
sudo touch /tmp/ownership_test/rootfile
sudo chown root:root /tmp/ownership_test/rootfile
ls -l /tmp/ownership_test/rootfile
rm /tmp/ownership_test/rootfile
# چرا موفق شدید؟
```

---

## منابع مرتبط

- [[Linux File Permissions]]
- [[Linux User and Group Management]]
- [[Special Permissions (SUID, SGID, Sticky Bit)]]
- [[Linux Directory Structure]]
- [[File System Security]]

---

#ownership #chown #chgrp #linux-security #file-management #lpic-1 #access-control