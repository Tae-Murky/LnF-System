```
# Lost & Found System (LnF System) 🎒🔍 (This project is part of the coursework for the Software Engineering course at King Mongkut's university of technology North Bangkok.)

A centralized web and mobile application designed to streamline reporting, tracking, and recovering lost and found items across a university campus. Built to accommodate both registered campus members and unregistered guests, the platform combines automated item matching with QR code-enabled public listings to maximize recovery rates.

---

## 📋 Table of Contents
* [Features](#-features)
* [System Stakeholders](#-system-stakeholders)
* [System Workflows](#-system-workflows)
* [Tech Stack (Placeholder)](#-tech-stack)
* [Getting Started](#-getting-started)
* [Project Structure](#-project-structure)
* [Contributing](#-contributing)
* [License](#-license)

---

## ✨ Features

* **Automated Match Notifications:** Cross-references newly reported found items against active lost-item reports and alerts potential owners via real-time push notifications.
* **No-Login Public Search (Guest Mode):** Generates a unique QR code and shareable link for every found item, allowing anyone to browse and search listings without registering an account.
* **In-App Messaging:** Direct chat functionality enabling finders and owners to coordinate item verification and pickup.
* **Ownership Verification & Handover Tracking:** Built-in administrative review workflow requiring proof of ownership before items are released.
* **Campus Drop-Off Mapping:** Interactive map highlighting designated Lost & Found drop-off boxes and security stations around campus.

---

## 👥 System Stakeholders

| Role | Key Responsibilities |
| :--- | :--- |
| **Owner** (Student / Campus Member) | Submits lost-item reports, searches found listings, provides proof of ownership, and schedules pickups. |
| **Finder** | Logs found items with photos and location tags, communicates with owners, and deposits items at drop-off points. |
| **University Staff** | Reviews reports, manages physical storage of deposited items, verifies ownership claims, and logs completed handovers. |
| **Security Personnel** | Receives items found on campus grounds, verifies incident locations, coordinates with staff/owners, and oversees secure handovers. |
| **System Administrator** | Manages user accounts, role-based access control (RBAC), system monitoring, and database security/backups. |

---

## 🔄 System Workflows

### Scenario 1: Owner Information Exists in System
1. **Report:** The **Finder** logs the found item in the app.
2. **Match:** The system scans active lost-item reports for matching descriptions/categories.
3. **Notify:** If a match is found, the system triggers an automated push notification to the **Owner**.
4. **Recover:** The **Owner** connects with the finder or campus staff to claim the item.

### Scenario 2: Owner Information Unknown (Guest / No Match)
1. **Publish:** The **Finder** photographs the item and publishes a public listing.
2. **Generate QR:** The system creates a unique **QR Code** and public URL for the listing.
3. **Search:** The **Owner** scans the QR code or visits the web portal to search without creating an account.
4. **Claim:** Upon identifying their item, the **Owner** submits a claim request.
5. **Verify:** **University Staff** verify proof of ownership before completing the handover.

---

## 🛠 Tech Stack
*(Update this section with your actual technologies)*

* **Frontend:** 
* **Backend:** 
* **Database:** 
* **Storage & Services:** 

---

## 🚀 Getting Started

### Prerequisites
---


---

## 🤝 Contributing
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m 'Add some amazing feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request.

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.
```
