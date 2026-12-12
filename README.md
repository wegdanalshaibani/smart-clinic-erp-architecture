# Smart Clinic Management System (Nabdh Al Hayat) — Healthcare ERP Architecture

**Status:** In Production • **Scale:** 3 Healthcare Clinics • **10,000+ Records** • **99.9% Uptime** • **Case Study:** [LinkedIn Post](https://www.linkedin.com/posts/wegdan-mohammed-al-shaibani-666426147_aesaeqaeuaeyaerabraepaesaetaebaesaecaepaeyaepaes-activity-7421356338775031808-m9T-)

> *Note: This repository contains the sanitized architecture overview and leadership case study. Production source code and patient data remain private.*

---

## English Overview

An **offline-first clinical ERP platform** designed to unify patient records, doctor consultations, queue management, and billing workflows across multiple healthcare facilities with strict data integrity and security.

### Role: Technical Project Lead & Solutions Architect (Codense Software Solutions)
- Directed end-to-end delivery milestones, Clean Architecture modularization, and UI sprint alignment.
- Defined data privacy, offline sync conflict-resolution, and disaster recovery strategies.
- Led deployment containerization and automated daily backup pipelines.

### System Architecture

```mermaid
flowchart TD
    APP[Flutter Desktop & Mobile App<br/>Clean Architecture] --> LOCAL[(Local SQLite<br/>AES-256 Encrypted)]
    LOCAL <--> SYNC[Offline-First Sync Engine]
    SYNC <--> SUPA[(Supabase / PostgreSQL<br/>RLS & Audit Logs)]
    SUPA --> DOCKER[Docker Containerized Services<br/>Automated Daily Backups]
```

### Core Tech Stack
`Flutter` • `Dart` • `Clean Architecture` • `Supabase` • `PostgreSQL` • `SQLite` • `AES-256` • `Docker`

### Business Impact
- **3 active healthcare facilities** running in production.
- **10,000+ patient records** managed with **99.9% uptime**.
- **Zero data loss** during intermittent internet connectivity via encrypted local persistence.

---

<div dir="rtl" align="right">

## نبذة بالعربية — نظام إدارة العيادات الذكية (نبض الحياة)

منصة **ERP طبية تعمل بدون إنترنت أولاً (Offline-First)** لتوحيد سجلات المرضى، استشارات الأطباء، إدارة قوائم الانتظار، والفوترة عبر عدة منشآت صحية بأعلى معايير الأمان واستمرارية الأعمال.

### الدور: قائد المشروع التقني ومهندس المعمارية
- قيادة مراحل التسليم وتنسيق السبرنتات بين المطورين وتصميم المعمارية النظيفة (`Clean Architecture`).
- تصميم آلية المزامنة وحل تعارضات البيانات عند العمل بدون إنترنت.
- إعداد النشر عبر حاويات `Docker` والنسخ الاحتياطي الآلي اليومي.

### الأثر والنتائج
- يعمل حالياً في الإنتاج داخل **3 عيادات ومراكز طبية**.
- إدارة أكثر من **10,000 سجل مريض** بنسبة استقرار **99.9%**.
- تشفير محلي للبيانات الحساسة بمعيار **AES-256** مع حماية كاملة عند انقطاع الشبكة.

</div>
