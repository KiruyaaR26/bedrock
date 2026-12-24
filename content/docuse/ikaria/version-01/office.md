---
date: 2026-12-24T09:00:00+07:00
title: "Office Installation"
sorts: 4
heros:
    lead_bold: Learn by Doing,
    lead_base: Not Just Watching
    feat:
        darks: guides-light.png
        light: guides-light.png
    action_1:
        name: Konten
        icon: ph-rocket-launch
        link: https://test.com
    action_2:
        name: Pengelola
        icon: ph-users
        link: https://test.com 
    init: init 5
    peel: Baca dan diskusikan
    desc: Panduan praktis yang mudah diikuti, mulai dari pengaturan dasar hingga tips penggunaan harian di Radova Linux.
owner: gibran-zizzami
description: "Daftar rilis resmi Radova Linux berbasis chapter kepulauan Jepang dengan dukungan LTS dan pembaruan keamanan bulanan."
---

## Libreoffice
LibreOffice is a popular open-source office suite for creating and editing various types of documents, ranging from text documents (Writer) and spreadsheets (Calc) to presentation slides (Impress).

For the stable version, use the following command:
```
sudo pacman -S libreoffice-still 
```

This version receives the latest feature updates sooner than the stable version. It is suitable for those who want to try out the newest features in LibreOffice.
```
sudo pacman -S libreoffice-fresh
```

## WPS Office
WPS Office for Linux is a proprietary alternative to Microsoft Office, featuring a modern user interface that supports cross-device file transfers and cloud backups. The software suite includes Writer, Presentation, and Spreadsheets.

To install WPS Office, use the following command:
```
yay -S wps-office
```

## OnlyOffice
OnlyOffice is a free, open-source office suite designed for creating, editing, and collaborating on text documents, spreadsheets, presentations, and PDF files.

To install OnlyOffice, use the following command:
```
yay -S onlyoffice-bin
```