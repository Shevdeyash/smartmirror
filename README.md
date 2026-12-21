
# 🪞 Smart Mirror – Raspberry Pi 4 Based Interactive Display

A Raspberry Pi 4-powered Smart Mirror system featuring a centralized host interface for authentication and content management, alongside a dedicated mirror display that presents synchronized content and essential everyday information.

---

## 📦 Project Overview

The Smart Mirror project explores the integration of web technologies and embedded computing to create an interactive information display using a Raspberry Pi 4.

The system is designed around two separate interfaces:

**1. Host Interface – Login & Content Management**

A web-based interface that allows the host to log in and manage the content intended for display on the Smart Mirror. Content configured through this interface is made available to the mirror display.

**2. Mirror Interface – Display System**

A dedicated display interface running on a Raspberry Pi 4 and connected to a mirror display. It presents the content managed through the host interface.

When no custom content is available, the mirror switches to its default information display, providing useful details such as:

- Current time and date.
- Weather information.
- Other essential information and display elements.

The system is designed as a non-touch display, maintaining the core Smart Mirror experience without requiring direct touchscreen interaction.

---

## 🚀 Features

- 🖥️ **Dual Interface Architecture:** Separate host-side management and mirror-side display interfaces.
- 🔐 **Host Authentication:** Login interface for accessing the content management system.
- 📡 **Content Synchronization:** Content managed through the host interface is reflected on the Raspberry Pi mirror display.
- 🕒 **Time & Date Display:** Displays essential time-related information when no custom content is available.
- 🌤️ **Weather Information:** Provides weather details through the default mirror interface.
- 🔄 **Default Display Mode:** Automatically presents the default information layout when custom host content is unavailable.
- 🍓 **Raspberry Pi Integration:** Designed to operate through Raspberry Pi 4 as the mirror display system.
- 🪞 **Non-Touch Display:** Provides the Smart Mirror experience through a dedicated display without touchscreen interaction.

---

## ⚙️ System Architecture

The project operates through two primary components:

| Component | Responsibility |
|---|---|
| Host Interface | Login, access and content management |
| Mirror Interface | Displays synchronized host content and default information |
| Raspberry Pi 4 | Runs the dedicated mirror display |
| Mirror Display | Presents the interface and information visually |

### System Workflow

1. The host accesses the management interface through the login page.
2. The host manages the content intended for the mirror.
3. The configured content is synchronized with the mirror interface.
4. The Raspberry Pi 4 runs the mirror display and presents the available content.
5. When custom content is unavailable, the default display provides time, weather and other essential information.

---

## 🛠️ Technologies & Hardware

**Hardware**
- Raspberry Pi 4
- Mirror display setup

**Software & Web Technologies**
- HTML5
- CSS3
- JavaScript
- Web-based host and display interfaces

---

## 📁 Project Structure

```text
smartmirror/
│
└── smart mirror/
    │
    ├── assets/
    │   ├── css/
    │   ├── js/
    │   └── SM images/
    │
    ├── pages/
    │   ├── about.html
    │   └── login.html
    │
    ├── server/
    │
    └── index.html
```

---

## 🎯 Project Objective

The objective is to transform a conventional mirror into an information display that combines everyday utility with a manageable digital interface.

By separating content management from the mirror display, the system provides a practical way to control displayed information while retaining its default Smart Mirror functionality.

---

## 👨‍💻 Developer

**Yash Shevde**

Electronics & Telecommunication Engineering

[GitHub](https://github.com/Shevdeyash)

---

<p align="center">
  <i>Turning an everyday mirror into a smarter display.</i>
</p>
