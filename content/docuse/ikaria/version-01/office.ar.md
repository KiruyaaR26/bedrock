---
date: 2026-12-24T09:00:00+07:00
title: "تثبيت البرامج المكتبية"
sorts: 4
heros:
    lead_bold: تعلّم بالممارسة،
    lead_base: لا بالمشاهدة فحسب
    feat:
        darks: guides-light.png
        light: guides-light.png
    action_1:
        name: المحتوى
        icon: ph-rocket-launch
        link: https://test.com
    action_2:
        name: المشرفون
        icon: ph-users
        link: https://test.com
    init: init 5
    peel: اقرأ وناقش
    desc: دليل عملي سهل الاتباع، يبدأ من الإعدادات الأساسية وصولًا إلى نصائح الاستخدام اليومي على رادوفا لينكس.
owner: gibran-zizzami
description: "قائمة الإصدارات الرسمية لتوزيعة رادوفا لينكس المبنية على فصول الأرخبيل الياباني، مع دعم طويل الأمد (LTS) وتحديثات أمنية شهرية."
---

## LibreOffice
يعد LibreOffice حزمة برامج مكتبية مفتوحة المصدر وشائعة لإنشاء مختلف أنواع المستندات وتحريرها، بدءًا من المستندات النصية (Writer) وجداول البيانات (Calc) وصولًا إلى شرائح العروض التقديمية (Impress).

للإصدار المستقر، استخدم الأمر:
```
sudo pacman -S libreoffice-still
```

للإصدار الذي يحصل دائمًا على أحدث تحديثات الميزات بسرعة أكبر مقارنةً بالإصدار المستقر. وهو مناسب لك إذا كنت ترغب في تجربة أحدث ميزات LibreOffice:
```
sudo pacman -S libreoffice-fresh
```

## WPS Office
يعد WPS Office لنظام لينكس بديلًا احتكاريًا لحزمة Microsoft Office، بواجهة مستخدم حديثة تدعم نقل الملفات بين الأجهزة والنسخ الاحتياطي إلى السحابة. وتشمل هذه الحزمة البرمجية تطبيقات Writer و Presentation و Spreadsheets.

لتثبيت WPS Office، استخدم الأمر:
```
yay -S wps-office
```

## OnlyOffice
يعد OnlyOffice حزمة برامج مكتبية مجانية ومفتوحة المصدر صممت لإنشاء المستندات النصية وجداول البيانات والعروض التقديمية وملفات PDF وتحريرها والتعاون عليها.

لتثبيت OnlyOffice، استخدم الأمر:
```
yay -S onlyoffice-bin
```
