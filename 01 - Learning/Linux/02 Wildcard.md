 # Wildcards در لینوکس (الگوهای جایگزین)

#linux #bash #shell #wildcards #pattern-matching

---

## مقدمه

Wildcards یا الگوهای جایگزین، کاراکترهای ویژه‌ای هستند که برای جستجو و مطابقت با نام فایل‌ها و دایرکتوری‌ها استفاده می‌شوند. این الگوها به شما امکان می‌دهند با یک دستور، روی چندین فایل عملیات انجام دهید.

---

## انواع Wildcards

### 1. ستاره `*` (Asterisk)

**کاربرد**: مطابقت با هر تعداد کاراکتر (صفر یا بیشتر)

```bash
# مطابقت با تمام فایل‌ها
ls *

# فایل‌هایی که با "file" شروع می‌شوند
ls file*

# فایل‌هایی که با ".txt" تمام می‌شوند
ls *.txt

# فایل‌هایی که حاوی "report" هستند
ls *report*
```

#### مثال‌های عملی:

```bash
# حذف تمام فایل‌هایی که "xy" دارند
rm *xy*

# کپی تمام فایل‌های PNG
cp *.png /backup/

# نمایش فایل‌های شروع‌شده با "test"
ls test*
```

---

### 2. علامت سوال `?` (Question Mark)

**کاربرد**: مطابقت با دقیقاً یک کاراکتر

```bash
# فایل‌های 3 کاراکتری که با "ab" شروع می‌شوند
ls ab?

# فایل‌های با الگوی file1.txt, file2.txt, ...
ls file?.txt

# مطابقت با test1, test2, ... (یک رقم)
ls test?
```

#### مثال‌های عملی:

```bash
# فایل‌هایی مانند a1, a2, a3, ...
ls a?

# فایل‌های با دقیقاً 5 کاراکتر
ls ?????

# doc1.pdf, doc2.pdf, ...
ls doc?.pdf
```

---

### 3. براکت `[]` (Square Brackets)

**کاربرد**: مطابقت با یکی از کاراکترهای داخل براکت

```bash
# مطابقت با file1, file2, file3
ls file[123]

# مطابقت با a, b, یا c
ls [abc]*

# مطابقت با اعداد 0 تا 9
ls file[0-9]

# مطابقت با حروف کوچک a تا z
ls [a-z]*

# مطابقت با حروف بزرگ A تا Z
ls [A-Z]*
```

#### مثال‌های پیشرفته:

```bash
# فایل‌هایی که حاوی b یا c هستند
ls -l *[bc]*

# شروع با عدد
ls [0-9]*

# شروع با حرف کوچک
ls [a-z]*

# ترکیب اعداد و حروف
ls [a-zA-Z0-9]*
```

#### نفی (Negation):

```bash
# همه به جز اعداد
ls [!0-9]*

# همه به جز a, b, c
ls [!abc]*

# همه به جز حروف کوچک
ls [!a-z]*
```

---

### 4. آکولاد `{}` (Curly Braces - Brace Expansion)

**کاربرد**: ایجاد توالی یا لیست از مقادیر

```bash
# ایجاد فایل‌های شماره‌دار
touch file{1..5}.txt
# ایجاد می‌کند: file1.txt, file2.txt, file3.txt, file4.txt, file5.txt

# ایجاد فایل‌های abc1-xyz تا abc9-xyz
touch abc{1..9}-xyz

# ایجاد دایرکتوری‌های ماهانه
mkdir {Jan,Feb,Mar,Apr}-2024

# ایجاد توالی با گام مشخص
echo {0..10..2}
# خروجی: 0 2 4 6 8 10

# ایجاد توالی حروف
echo {a..z}
# خروجی: a b c d e ... z
```

#### مثال‌های عملی:

```bash
# ایجاد ساختار دایرکتوری
mkdir -p project/{src,bin,doc,test}

# ایجاد فایل‌های پشتیبان
cp file.txt{,.backup}
# معادل: cp file.txt file.txt.backup

# حذف فایل‌های خاص
rm file{1,3,5}.txt

# کپی به چند مقصد
cp file.txt /path1/ /path2/ /path3/
```

---

### 5. بک‌اسلش `\` (Backslash - Escape Character)

**کاربرد**: غیرفعال کردن معنی خاص کاراکترهای ویژه

```bash
# جستجوی فایل با نام واقعی "file*.txt"
ls file\*.txt

# فایلی با فاصله در نام
ls My\ Document.txt

# فایلی با علامت سوال در نام
ls what\?.txt

# استفاده از $ به صورت لفظی
echo \$HOME
# خروجی: $HOME (نه مقدار متغیر)
```

---

### 6. کاراکترهای Regex: `^` و `$`

> ⚠️ **توجه**: این کاراکترها در wildcards معمولی کاربرد ندارند، اما در Regular Expressions (Regex) استفاده می‌شوند.

#### استفاده در grep و sed:

```bash
# خطوطی که با "Hello" شروع می‌شوند
grep "^Hello" file.txt

# خطوطی که با "End" تمام می‌شوند
grep "End$" file.txt

# خطوط خالی
grep "^$" file.txt

# خطوطی که فقط شامل اعداد هستند
grep "^[0-9]*$" file.txt
```

---

## جدول خلاصه Wildcards

| Wildcard | نام | کاربرد | مثال | مطابقت |
|----------|-----|--------|------|---------|
| `*` | Asterisk | هر تعداد کاراکتر | `*.txt` | file.txt, doc.txt, ... |
| `?` | Question Mark | یک کاراکتر | `file?.txt` | file1.txt, fileA.txt |
| `[]` | Brackets | یکی از کاراکترها | `[abc]*` | apple, banana, cat |
| `[!]` | Negation | به جز این کاراکترها | `[!0-9]*` | abc, xyz (نه 123) |
| `{}` | Braces | توالی یا لیست | `{1..5}` | 1 2 3 4 5 |
| `\` | Backslash | Escape | `\*` | کاراکتر * خود |
| `^` | Caret | شروع خط (regex) | `^Hello` | خطوط شروع با Hello |
| `$` | Dollar | پایان خط (regex) | `End$` | خطوط پایان با End |

---

## مثال‌های کاربردی ترکیبی

### سناریو 1: مدیریت فایل‌های پروژه

```bash
# ایجاد فایل‌های شماره‌دار
touch abc{1..9}-xyz

# حذف فایل‌هایی که "xy" دارند
rm *xy*

# نمایش فایل‌هایی که b یا c دارند
ls -l *[bc]*

# کپی فایل‌های با پسوند خاص
cp *.[ch] /backup/
```

### سناریو 2: جستجوی پیشرفته

```bash
# فایل‌های شروع با حرف بزرگ
ls [A-Z]*

# فایل‌های 4 کاراکتری
ls ????

# فایل‌های با شماره 1 تا 5
ls file[1-5].txt

# ترکیب wildcards
ls test[0-9]?.log
```

### سناریو 3: عملیات انبوه

```bash
# تغییر نام دسته‌جمعی
for file in *.txt; do
    mv "$file" "${file%.txt}.md"
done

# حذف فایل‌های موقت
rm *~ *.bak *.tmp

# آرشیو فایل‌های خاص
tar -czf backup.tar.gz *.{jpg,png,gif}
```

---

## نکات مهم و توصیه‌ها

### ⚠️ احتیاط در استفاده:

```bash
# خطرناک! حذف تمام فایل‌ها
rm *

# ایمن‌تر: بررسی قبل از حذف
ls *
rm *

# استفاده از گزینه تعاملی
rm -i *
```

### ✅ بهترین روش‌ها:

```bash
# استفاده از따옴표 برای نام فایل‌های دارای فاصله
rm "My File.txt"

# آزمایش با ls قبل از عملیات
ls *.txt
rm *.txt

# استفاده از find برای جستجوی پیچیده
find . -name "*.log" -type f
```

---

## تفاوت Wildcards و Regular Expressions

| ویژگی | Wildcards | Regex |
|-------|-----------|-------|
| محیط استفاده | Shell (ls, rm, cp) | grep, sed, awk |
| `*` | هر تعداد کاراکتر | صفر یا بیشتر از قبلی |
| `.` | کاراکتر معمولی | هر کاراکتری |
| `?` | یک کاراکتر | صفر یا یک از قبلی |
| `[]` | یکی از کاراکترها | یکی از کاراکترها |

---

## تمرین‌های عملی

```bash
# 1. ایجاد 10 فایل تست
touch test{1..10}.txt

# 2. نمایش فایل‌های زوج
ls test[2468].txt

# 3. حذف فایل‌های فرد
rm test[13579].txt

# 4. ایجاد ساختار پروژه
mkdir -p project/{src/{js,css},docs,tests}

# 5. کپی فایل‌های کد
cp *.{js,css,html} /backup/

# 6. جستجوی فایل‌های بزرگ
find . -name "*.log" -size +10M
```

---

## منابع مرتبط

- [[Bash Scripting Advanced]]
- [[Regular Expressions Guide]]
- [[Linux File Management]]
- [[Shell Pattern Matching]]

---

#bash-basics #file-operations #pattern-matching #lpic-1 #linux-commands
