# 🐙 GitHub Profile Finder

### Search GitHub users and explore their profiles and repositories!

GitHub Profile Finder is a web application built using HTML, CSS, and JavaScript that allows users to search for GitHub profiles and explore their personal information, statistics, and public repositories using the GitHub API.

---
## 🌐 Live 

(https://rahafjadallah.github.io/github-finder/)

---

## 📸 Preview

https://rahafjadallah.github.io/github-finder/<img width="1366" height="649" alt="image" src="https://github.com/user-attachments/assets/635d9799-ae06-489f-8735-4cfffae22adb" />

---

## ✨ Features

- Search GitHub users by username.
- Display user profile information.
- Show profile avatar, name, username, and bio.
- Display location and account creation date.
- Show followers, following, and public repositories count.
- Display company, website, and Twitter information when available.
- Fetch and display the latest 6 public repositories.
- Show repository descriptions and programming languages.
- Display repository stars and forks.
- Show the last updated date of each repository.
- Direct links to GitHub profiles and repositories.
- Error handling for invalid usernames and failed requests.
- Search using the Enter key or the search button.

---

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- GitHub REST API
- Fetch API
- Async/Await
- DOM Manipulation
- JSON
- Event Handling

---

## 🌐 API Used

This project uses the **GitHub REST API** to retrieve user profiles and repository information.

API Endpoints:

**1. Get User Information**

```text
https://api.github.com/users/{username}
```

**2. Get User Repositories**

```text
https://api.github.com/users/{username}/repos
```

---

## ⚙️ How It Works

1. Enter a GitHub username in the search field.
2. Click the search button or press Enter.
3. The application fetches user information from the GitHub API.
4. Display the user's profile and statistics.
5. Fetches the user's public repositories.
6. Displays repository details, including programming language, stars, forks, and last updated date.
7. Click on a profile or repository link to explore it directly on GitHub.

---

## 📂 Project Structure

```text
GitHub-Profile-Finder/
│
├── index.html
├── style.css
├── index.js
└── README.md
```

---

## 📚 What I Learned

- Working with external REST APIs.
- Fetching data using the Fetch API.
- Handling asynchronous operations with Async/Await.
- Making multiple API requests.
- Handling HTTP errors using `response.ok`.
- Working with JSON data.
- Creating dynamic HTML elements using `createElement()`.
- Adding elements to the DOM using `appendChild()`.
- DOM manipulation and event handling.
- Formatting dates using `toLocaleDateString()`.
- Using template literals and conditional rendering.
- Handling errors using Try/Catch.

---

## 🚀 Future Improvements

- [ ] Add pagination for repositories.
- [ ] Add repository filtering and sorting.
- [ ] Add a loading animation.
- [ ] Add dark mode.
- [ ] Improve search experience with real-time suggestions.
- [ ] Add GitHub repository details.

---

## ▶️ Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/GitHub-Profile-Finder.git
   ```

2. Open the project folder.

3. Run `index.html` in your browser or use the Live Server extension in VS Code.

---

## 👩‍💻 Author

**Rahaf Jadallah**

---

⭐ If you like this project, feel free to star the repository!
