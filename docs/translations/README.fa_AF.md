[![Open Source Love](https://firstcontributions.github.io/open-source-badges/badges/open-source-v1/open-source.svg)](https://github.com/firstcontributions/open-source-badges)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Open Source Helpers](https://www.codetriage.com/roshanjossey/first-contributions/badges/users.svg)](https://www.codetriage.com/roshanjossey/first-contributions)

<p align="right">

# اولین سهم‌گیری‌ها

این پروژه برای ساده‌کردن و راهنمایی مسیر سهم‌گیری تازه‌کارها در پروژه‌های متن‌باز ساخته شده است. اگر می‌خواهید اولین سهم‌گیری خود را انجام دهید، مراحل زیر را دنبال کنید.

_اگر با خط فرمان (CLI) راحت نیستید، می‌توانید از [راهنمای ابزارهای گرافیکی (GUI)](#آموزش-سهم‌گیری-با-ابزارهای-گرافیکی) استفاده کنید._

<img align="left" width="300" src="https://firstcontributions.github.io/assets/Readme/fork.png" alt="فورک کردن مخزن" />

#### اگر Git را روی کمپیوتر خود ندارید، می‌توانید آن را از این‌جا نصب کنید:
https://help.github.com/articles/set-up-git/

---

## فورک کردن مخزن

برای آغاز، روی دکمه **Fork** در بالای این صفحه کلیک کنید. با این کار، یک نسخه از این مخزن در حساب گیت‌هاب شما ساخته می‌شود.

---

## کلون کردن مخزن

<img align="left" width="300" src="https://firstcontributions.github.io/assets/Readme/clone.png" alt="کلون کردن مخزن" />

اکنون باید مخزن فورک‌شده را روی کمپیوتر خود کلون کنید.

وارد حساب گیت‌هاب خود شوید، مخزن فورک‌شده را باز کنید، روی دکمه **Code** کلیک کنید و آدرس مخزن را کپی نمایید.

سپس یک ترمینال باز کرده و دستور زیر را اجرا کنید:

```bash
git clone "url you just copied"
````

در این‌جا، آدرس مخزن فورک‌شده را بدون علامت نقل‌قول قرار دهید.

<img align="left" width="300" src="https://firstcontributions.github.io/assets/Readme/copy-to-clipboard.png" alt="کپی کردن آدرس مخزن" />

برای نمونه:

```bash
git clone https://github.com/your-username/first-contributions.git
```

به‌جای `your-username`، نام حساب گیت‌هاب خود را بنویسید.

---

### ساختن یک شاخه

اگر در پوشه مخزن نیستید، ابتدا وارد آن شوید:

```bash
cd first-contributions
```

یک شاخه جدید بسازید:

```bash
git checkout -b your-new-branch-name
```

برای نمونه:

```bash
git checkout -b add-your-name
```

---

### ایجاد تغییرات و ثبت آن‌ها

فایل `Contributors.md` را باز کنید و نام خود را به فهرست اضافه نمایید. نام خود را نه در آغاز و نه در پایان، بلکه در میان فهرست قرار دهید.

پس از ذخیره فایل، وضعیت مخزن را بررسی کنید:

```bash
git status
```

تغییرات را اضافه کنید:

```bash
git add Contributors.md
```

سپس تغییرات را ثبت کنید:

```bash
git commit -m "Add <your-name> to Contributors list"
```

عبارت `<your-name>` را با نام خود جایگزین کنید.

---

## فرستادن تغییرات

تغییرات ثبت‌شده را به گیت‌هاب بفرستید:

```bash
git push origin <your-branch-name>
```

به‌جای `<your-branch-name>`، نام شاخه‌ای را که ساخته‌اید بنویسید.

---

## ثبت Pull Request

به مخزن فورک‌شده خود در گیت‌هاب بروید. گزینه **Compare & pull request** را مشاهده خواهید کرد. روی آن کلیک کنید.

<img src="https://firstcontributions.github.io/assets/Readme/compare-and-pull.png" alt="ساخت Pull Request" />

در صفحه بعد، Pull Request خود را ثبت کنید.

<img src="https://firstcontributions.github.io/assets/Readme/submit-pull-request.png" alt="ارسال Pull Request" />

پس از بررسی، تغییرات شما به مخزن اصلی اضافه خواهد شد و یک ایمیل دریافت می‌کنید.

---

## گام بعدی چیست؟

شما اولین سهم‌گیری خود را در یک پروژه متن‌باز انجام دادید.

می‌توانید این کار را با دیگران شریک سازید:
[https://firstcontributions.github.io/#social-share](https://firstcontributions.github.io/#social-share)

همچنین می‌توانید سهم‌گیری خود را در پروژه‌های دیگر ادامه دهید. فهرست پروژه‌های مناسب برای شروع در این‌جا قرار دارد:
[https://firstcontributions.github.io/#project-list](https://firstcontributions.github.io/#project-list)

### اطلاعات بیشتر

[additional-material/git_workflow_scenarios/additional-material.md](additional-material/git_workflow_scenarios/additional-material.md)

---

## آموزش سهم‌گیری با ابزارهای گرافیکی

| <a href="../gui-tool-tutorials/github-desktop-tutorial.md"><img alt="GitHub Desktop" src="https://desktop.github.com/images/desktop-icon.svg" width="100"></a> | <a href="../gui-tool-tutorials/github-windows-vs2017-tutorial.md"><img alt="Visual Studio" src="https://upload.wikimedia.org/wikipedia/commons/c/cd/Visual_Studio_2017_Logo.svg" width="100"></a> | <a href="../gui-tool-tutorials/gitkraken-tutorial.md"><img alt="GitKraken" src="https://firstcontributions.github.io/assets/gui-tool-tutorials/gitkraken-tutorial/gk-icon.png" width="100"></a> | <a href="../gui-tool-tutorials/github-windows-vs-code-tutorial.md"><img alt="VS Code" src="https://upload.wikimedia.org/wikipedia/commons/1/1c/Visual_Studio_Code_1.35_icon.png" width="100"></a> | <a href="../gui-tool-tutorials/sourcetree-macos-tutorial.md"><img alt="Sourcetree" src="https://wac-cdn.atlassian.com/dam/jcr:81b15cde-be2e-4f4a-8af7-9436f4a1b431/Sourcetree-icon-blue.svg" width="100"></a> | <a href="../gui-tool-tutorials/github-windows-intellij-tutorial.md"><img alt="IntelliJ IDEA" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/9c/IntelliJ_IDEA_Icon.svg/512px-IntelliJ_IDEA_Icon.svg.png" width="100"></a> |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub Desktop                                                                                                                                                 | Visual Studio                                                                                                                                                                                     | GitKraken                                                                                                                                                                                       | VS Code                                                                                                                                                                                           | Sourcetree                                                                                                                                                                                                    | IntelliJ IDEA                                                                                                                                                                                                                         |

</p>
