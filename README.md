# 📝 Notes App

A minimalist and intuitive notes-taking web app built with **JavaScript**, **HTML**, and **CSS**. It allows users to create, edit, and delete notes directly in the browser, with automatic saving via `localStorage`.

## 🔗 Live Demo

Try it out here: [notws.netlify.app](https://notws.netlify.app/)  
No sign-up required — just start typing!

## ✨ Features

- 🆕 Create new notes with a single click
- ✏️ Edit notes inline using `contenteditable`
- 🗑️ Delete notes with a simple click on the trash icon
- 💾 Auto-save notes to `localStorage` for persistence
- ⌨️ Press `Enter` to insert a line break instead of submitting

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla)
- Browser `localStorage`

## 📦 How It Works

- **Note Creation**: Clicking the "Create" button adds a new editable `<p>` element with a delete icon.
- **Note Editing**: Notes are editable inline and saved automatically on keyup.
- **Note Deletion**: Clicking the trash icon removes the note and updates storage.
- **Persistence**: Notes are stored in `localStorage` and loaded on page refresh.

## 🚀 Getting Started

To run locally:

```bash
git clone https://github.com/your-username/notes-app.git
cd notes-app
open index.html
