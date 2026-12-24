<div align="center">
  <h1>🎓 Univerity</h1>
  <p><b>Веб-платформа для управления домашними заданиями и учебным процессом (прототип Дневник.ру)</b></p>

  <p>
    <a href="https://univerity.vercel.app">
      <img src="https://img.shields.io/badge/Demo-univerity.vercel.app-black?style=flat-square&logo=vercel" alt="Vercel Demo">
    </a>
    <a href="https://docs.google.com/document/d/12WNwVlm4vfvRm064K8PBZXcd6elxkIvgMSfH7R1hLtE/edit?tab=t.0#heading=h.z1tpcekm60yo">
      <img src="https://img.shields.io/badge/Docs-Описание_проекта-4285F4?style=flat-square&logo=googledocs&logoColor=white" alt="Project Docs">
    </a>
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
    <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
    <img src="https://img.shields.io/github/last-commit/Dend1t/univerity?style=flat-square" alt="Last Commit">
  </p>
</div>

---

## 📖 О проекте

**Univerity** — это веб-приложение для студентов и преподавателей, созданное как удобный прототип электронного дневника (аналог *Дневник.ру*). Позволяет отслеживать домашние задания, расписание и учебные материалы через современный веб-интерфейс.

* 🌐 **Рабочая версия:** [univerity.vercel.app](https://univerity.vercel.app)
* 📄 **Документация и ход разработки:** [Google Docs — Univerity project](https://docs.google.com/document/d/12WNwVlm4vfvRm064K8PBZXcd6elxkIvgMSfH7R1hLtE/edit?tab=t.0#heading=h.z1tpcekm60yo)

---

## 🛠 Стек технологий

* **Язык:** TypeScript
* **Сборщик / Frontend:** Vite
* **Backend / API:** Serverless Functions (`api/`)
* **Хостинг и деплой:** Vercel

---

## 📂 Структура проекта

```text
univerity/
├── api/             # Серверные функции (API-эндпоинты для Vercel)
├── src/             # Исходный код клиентской части
├── index.html       # Точка входа HTML
├── package.json     # Зависимости и скрипты проекта
├── tsconfig.json    # Конфигурация TypeScript
├── vercel.json      # Настройки маршрутизации и деплоя на Vercel
└── vite.config.ts   # Конфигурация сборщика Vite
