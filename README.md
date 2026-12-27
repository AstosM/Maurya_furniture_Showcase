# Maurya_furniture_Showcase
# Maurya Furniture & Building Materials — Business Management App

An Android business-management mobile app built for a family-run wood/furniture and building-materials business. It replaces manual paper ledgers with a shared, real-time digital account book across multiple phones.

> **Note:** The source code is kept in a **private repository** to protect proprietary business logic and family shop data. This public repository serves as an architectural overview, feature showcase, and QA documentation hub.

---

## 🎯 Problem & Motivation
My father runs two businesses (custom woodwork/furniture and cement/sand supply) and previously tracked all customer, worker, and supplier accounts in paper registers. We needed a solution that:
- Syncs instantly across my father's and brother's phones.
- Preserves financial records in the cloud even if a device is lost or damaged.
- Provides a clean, bilingual (Hindi-English) interface accessible for an elderly user.

---

## ✨ Key Features
- **Customer Ledger & Carry-Forward:** Tracks Total, Paid, and Due balances with automatic previous-due carry-forward and confirmation prompts on edits/deletes.
- **Domain-Specific Unit Pricing:** Automated calculation engine supporting **per CFT**, **per inch**, **per foot**, **per piece**, and **per set**:
  $$\text{CFT} = \frac{\text{Length (ft)} \times \text{Width (in)} \times \text{Thickness (in)}}{144} \times \text{Pieces}$$
- **Workforce & Supplier Management:** Dedicated tracking for furniture workers, sand-filling labour, tractor-trolley drivers, and wood-cutting suppliers with order status tracking.
- **Building Materials Sales:** Tracks cement, sand, grit, and brick orders; driver and labour payouts automatically generate corresponding ledger entries.
- **One-Tap WhatsApp Bill Generation:** Renders formatted invoices (header, itemized rows, previous due, grand total, and footer) as shareable images via `react-native-view-shot` and `expo-sharing`.
- **Smart Rate List & Product Gallery:** Auto-fills reference rates during entry creation and organizes product photos by category with lazy-loaded thumbnails.
- **App Security & Privacy:** Biometric (fingerprint) + PIN lock via `expo-local-authentication` and `expo-secure-store`, hidden personal ledger via long-press gesture, and Firebase Firestore security rules pinned to an authorized UID.

---

## 🛠️ Tech Stack & Architecture

| Layer | Technology |
| :--- | :--- |
| **Framework** | React Native (Expo), TypeScript (`strict` / `tsc --noUnusedLocals`) |
| **Navigation** | React Navigation (Native Stack) |
| **Backend & Real-Time Sync** | Firebase Firestore (real-time snapshot listeners) |
| **Authentication** | Firebase Auth (UID-restricted Firestore security rules) |
| **Media & Sharing** | `react-native-view-shot`, `expo-sharing`, `expo-image-picker`, `expo-image-manipulator` |
| **Device Security** | `expo-secure-store`, `expo-local-authentication` |
| **Testing & QA** | Jest (`jest-expo`), Manual QA Test Plan & Execution Workbook |
| **Build & Distribution** | Expo Application Services (EAS Build — Signed Android APK) |

---

## 📱 App Screenshots
*(Upload 4–6 screenshots with blurred customer phone numbers/names to `/assets/screens/` in this public repo)*

| Lock Screen| Home Dashboard | Customer Ledger | Unit / CFT Calculator | WhatsApp Bill Preview |
| :---: | :---: | :---: | :---: | :---: |
| ![Lock](lock.png) | ![Home](home.png) | ![Ledger](ledger.png) | ![CFT](cft.png) | ![Bill](bill.png) |

---

## 🧪 Testing & Quality Assurance
To ensure zero financial calculation errors in daily shop operations, the app is verified through both automated and manual testing:
- **Unit Tests (Jest):** Automated test suites validating currency formatting, date parsing, CFT math, and `Total / Paid / Due` carry-forward edge cases.
- **Manual QA Workbook:** Structured test cases covering multi-device real-time sync latency, offline behavior, biometric lock fallback, and elderly-user UI accessibility — [View QA Test Documentation (Google Sheets)](https://docs.google.com/spreadsheets/d/1Nlmq5RmwEph0vfpzhGWCevQ4_VZBL5xGbGP0zj6vrRE/edit?usp=sharing).


---

## 🏗️ Engineering Highlights & Trade-offs
- **Performance Optimization:** Implemented lazy loading (thumbnail-first rendering) for the product gallery and memoized (`useMemo`) sorted transaction lists to prevent frame drops on mid-range Android devices.
- **Real-Time Sync vs. Offline Trade-off:** Used Firestore snapshot listeners for sub-second sync between two active devices without maintaining a custom backend. *(Planned upgrade: migrating to `@react-native-firebase` for persistent disk-cached offline writes).*
- **Security Posture:** Because the app uses a shared family login for quick device recovery, Firestore rules strictly lock read/write access to a single authorized `uid`, paired with local biometric/PIN gating.

---

## 👤 Author
**Ashutosh Maurya**  
GitHub: [@AstosM](https://github.com)
