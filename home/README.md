---
description: >-
  Panduan (tidak resmi) KSC (Kaspersky Security Center) — Konsol manajemen
  terpadu berbasis web untuk keamanan infrastruktur yang skalabel. Berdasarkan
  Asam dan Garam Kehidupan (baca: Pengalaman)
icon: k
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: false
  outline:
    visible: false
  pagination:
    visible: false
  metadata:
    visible: false
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: false
---

# KSC (Kaspersky Security Center) : Sebuah Panduan

&#x20;

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><h4><i class="fa-server" style="color:$primary;">:server:</i></h4></td><td><strong>Persiapan Installasi</strong></td><td>Panduan untuk persiapan server dan client sebelum installasi</td><td><a href="https://app.gitbook.com/s/SE28P1ZhvhV5zyCqMMhf/getting-started/quickstart">Quickstart</a></td><td><a href=".gitbook/assets/no-code.jpg">no-code.jpg</a></td></tr><tr><td><h4><i class="fa-gear-code" style="color:$primary;">:gear-code:</i></h4></td><td><strong>Instalasi &#x26; Konfig</strong></td><td>Langkah untuk melakukan instalasi pada Server dan Client</td><td><a href="https://app.gitbook.com/s/SE28P1ZhvhV5zyCqMMhf/getting-started/your-first-project">Your first project</a></td><td><a href=".gitbook/assets/hosted.jpg">hosted.jpg</a></td></tr><tr><td><h4><i class="fa-messages-question" style="color:$primary;">:messages-question:</i></h4></td><td><strong>Troubleshooting</strong></td><td>Semua kejadian yang aneh bin ajaib untuk permasalahan pada Server dan client</td><td><a href="https://app.gitbook.com/o/u29BGUdZIy9faN9Y6q65/s/bzgo3HmkaPUrCgeb9bZq/">API Reference</a></td><td><a href=".gitbook/assets/api-reference.jpg">api-reference.jpg</a></td></tr></tbody></table>

&#x20;

{% columns %}
{% column width="50%" %}
## Apa yang Harus Dipersiapkan?

KSC pada dasarnya adalah pusat pengaturan dan mangement untuk agent dan client Kaspersky.&#x20;

Dalam KSC sendiri ada 3 Module Wajib yang harus di install:

* **Administration Server:** Mesin pusat yang menyimpan seluruh data jaringan, kebijakan (_policy_), tugas (_task_), riwayat _event_, serta repositori paket instalasi.
* **Web Console & Administration Console:** Antarmuka bagi administrator untuk mengelola server. KSC menyediakan versi berbasis browser (_Web Console_) dan versi _desktop snap-in_ MMC (khusus Windows).
* **DBMS (Database Management System):** Basis data eksternal (seperti PostgreSQL, MariaDB/MySQL, atau MS SQL Server) tempat _Administration Server_ menyimpan konfigurasi dan log.

Instalasi pada ketiga module ini bisa diinstall secara tergabung pada 1 server maupun dipisah dengan server masing-masing sesuai dengan kebutuhan client.&#x20;

Sebagai gambaran diagram bawah ini menjelaskan bagaimana KSC bekerja

<figure><img src=".gitbook/assets/diagram.svg" alt=""><figcaption></figcaption></figure>

<a href="https://app.gitbook.com/s/SE28P1ZhvhV5zyCqMMhf/getting-started/getting-started" class="button primary" data-icon="rocket-launch">Get started</a> <a href="https://app.gitbook.com/o/u29BGUdZIy9faN9Y6q65/s/bzgo3HmkaPUrCgeb9bZq/" class="button secondary" data-icon="terminal">API reference</a>

&#x20;

&#x20;
{% endcolumn %}

{% column width="50%" %}
{% stepper %}
{% step %}
#### Hitung Kebutuhan Server

Ketahui kebutuhan untuk kapasitas server dan jumlah client yang akan ditampung.&#x20;

Untuk gambaran, ada 3 hal yang perlu ditanyakan / dikonsultasikan ke Tim Anda:

* Berapa jumlah client yang akan dipasang?
* Apakah akan di satu server atau dipisah?
* Bagaimana konfigurasi client-nya? Dalam 1 network yang sama atau pisah?

Gunakan Kalkulator dibawah ini untuk menghitung kebutuhan

<p align="center"><a href="https://gfdioni.github.io/ksc-calculator/" class="button primary">KSC Kalkulator</a></p>
{% endstep %}

{% step %}
#### Tentukan Cara Install

Apakah mau semua serba otomatis atau manual per module?
{% endstep %}

{% step %}
#### Hubungkan Client Pertama & Cek Permasalahan dan Troubleshooting

Biasanya, diawal-awal koneksi akan ada permasalahan yang tidak terduga
{% endstep %}

{% step %}
### Finalisasi dan Go Production

Setelah client pertama berhasil terhubung dan bisa menerima signal dari KSC maka dengan config dan settingan yang sama dapat dijalankan untuk client lainnya
{% endstep %}
{% endstepper %}
{% endcolumn %}
{% endcolumns %}

&#x20;

&#x20;

&#x20;

&#x20;

&#x20;
