# 🚀 Profile Registration Web App

A modern and responsive **Profile Registration System** built using HTML, CSS, and JavaScript, integrated with Supabase for backend data storage.

---

## 📌 Features

- ✅ Beautiful and responsive UI design
- ✅ Real-time form validation
- ✅ Password strength checker
- ✅ Profile photo upload preview
- ✅ Multi-select skills dropdown
- ✅ Hobbies selection with validation
- ✅ Toast notification system
- ✅ Supabase database integration
- ✅ Form reset functionality

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Supabase (REST API)
- **Hosting:** GitHub Pages

---

## 📷 Screenshots

<img width="1073" height="884" alt="Image" src="https://github.com/user-attachments/assets/8546e0a5-1ef7-415e-bcb5-b731019b1e66" />
---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
```

### 2. Open project

- Open `index.html` in browser

---

## 🔗 Supabase Setup

1. Create a project in Supabase
2. Create a table named `profiles`
3. Add columns:

| Column Name | Type |
|------------|------|
| full_name | text |
| email | text |
| password | text |
| phone | text |
| dob | date |
| gender | text |
| address | text |
| city | text |
| state | text |
| country | text |
| pincode | text |
| hobbies | json |
| skills | json |
| about | text |
| linkedin | text |
| portfolio | text |

4. Replace credentials in JS:

```js
const SUPABASE_URL = 'your-url';
const SUPABASE_ANON_KEY = 'your-key';
```

---

## 🚀 Deployment

- Push project to GitHub
- Go to **Settings → Pages**
- Enable GitHub Pages
- Your site will be live at:

```
https://yogesh-016.github.io/webpage.github.io/
```

---

## ⚠️ Note

- Password is stored as plain text (for learning purpose only)
- In production, use hashing (e.g., bcrypt)

---

## 📚 Learning Outcomes

- DOM manipulation
- Form validation techniques
- API integration using fetch()
- Working with Supabase
- Hosting using GitHub Pages

---

## 👨‍💻 Author

Yogesh S
