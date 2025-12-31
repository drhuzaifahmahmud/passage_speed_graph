

# Passage Graph Planner

## Overview

**Passage Graph Planner** ialah sebuah alat sokongan keputusan (decision-support tool) berasaskan web untuk perancangan dan pemantauan pelayaran, dibangunkan berlandaskan prinsip *Ocean Navigation* dan *Coastal Passage Planning* seperti yang dihuraikan dalam BR 45.

Aplikasi ini membolehkan pengguna membina **Passage Graph** yang memplot *Time* pada paksi X dan *Distance to Run* pada paksi Y, seterusnya menganalisis **Speed of Advance (SOA)**, kesan arus/tidal, latihan Zero-PIM, serta pematuhan kepada *Bubble Times* dan *Arrival Gates*.

> **Nota penting:** Alat ini adalah untuk tujuan perancangan dan pemantauan sahaja. Ia **bukan pengganti** kepada carta nautika, ECDIS / WECDIS, atau amalan navigasi profesional di atas jambatan.

---

## Key Concepts

### Speed of Advance (SOA)

SOA mewakili **kadar kemajuan bersih** sesebuah kapal terhadap jarak keseluruhan pelayaran, termasuk semua masa yang tidak menghasilkan kemajuan (contoh: Zero-PIM, latihan, holding, atau menunggu Arrival Gate).

Secara prinsip:
[
SOA = \frac{\text{Total Distance}}{\text{Total Elapsed Time}}
]

Semua pengiraan masa dibuat secara konsisten menggunakan **Zulu Time (UTC)** sebelum ditukar semula kepada masa tempatan untuk paparan.

---

### Passage Graph

Passage Graph digunakan untuk:

* Menentukan dan memantau SOA keseluruhan dan per segmen
* Menilai kesan arus / tidal yang menguntungkan atau tidak
* Merancang *rendezvous (R/Vs)*, latihan, dan Zero-PIM
* Menilai kedudukan **ahead / behind** berbanding garis *Average SOA*
* Mengawal ketepatan ETA melalui *Bubble Times* dan *Arrival Gates*

---

## Features

### A) Passage Parameters

* Plan name
* ETD (local) dengan pemilihan zon masa
* Total distance (NM)
* Target ETA (optional)
* Pengiraan automatik:

  * Passage time
  * Average SOA
  * Computed ETA
  * Required average SOA
  * Ahead / Behind pada masa semakan tertentu

---

### B) Segments

* Definisi pelayaran secara berperingkat (segments)
* Setiap segmen menyokong:

  * Nama segmen
  * Jarak (NM)
  * Plan speed (kn)
  * Current / tidal effect (kn)
* SOA segmen dikira sebagai:

  ```
  SOA = Plan Speed ± Current
  ```
* Sokongan input melalui jadual atau CSV

---

### C) Annotations & Events

* **Current / Tidal Zones**
* **Events & Gates**, termasuk:

  * Zero-PIM
  * Exercises
  * Bubble Times
  * Arrival Gates
* Setiap event boleh digunakan sebagai kekangan masa (time constraint)

---

### D) Passage Graph

* Plot sebenar laluan (actual profile)
* Garis *Average SOA* (dashed)
* Zon arus / tidal
* Event & gate markers
* Tooltip interaktif:

  * Masa
  * Distance to Run
  * SOA
  * Segmen
  * Ahead / Behind berbanding Average SOA

Graf direka menyerupai format manual BR45 untuk memudahkan pembacaan oleh navigator.

---

### F) Segment Results

Ringkasan terperinci setiap segmen:

* Distance
* Plan speed
* Current
* SOA
* Time taken
* Start time
* End time

---

## Time Zone Handling

* Semua pengiraan dilakukan dalam **UTC (Zulu)**.
* Input dan output masa dipaparkan semula dalam zon masa tempatan yang dipilih.
* Pendekatan ini mengelakkan kesilapan apabila:

  * Melintasi Greenwich Meridian
  * Melintasi International Date Line
  * Menggabungkan data daripada zon masa berbeza

---

## Intended Use

Passage Graph Planner direka untuk:

* Perancangan awal pelayaran
* Pemantauan kemajuan terhadap ETA
* Latihan navigasi dan pendidikan
* Sokongan keputusan taktikal dan operasi

Ia **tidak** menggantikan:

* Carta nautika rasmi
* ECDIS / WECDIS
* Tanggungjawab profesional Pegawai Navigasi

---

## Disclaimer

This application is provided as a **planning and monitoring aid only**.
The user remains fully responsible for safe navigation, compliance with regulations, and the use of official navigational publications and systems.
