<div align="center">

<img src="https://img.shields.io/badge/EDUVANCE-ONLINE_EXAMINATION-091228?style=for-the-badge&labelColor=F7A5A5" />

# 🎓 Eduvance
### Online Examination System

**Test Your Knowledge. Track Your Progress. Challenge Yourself.**

An interactive online examination frontend built with HTML, CSS, and JavaScript.

<br/>

<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=323330" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/DaisyUI-5A0EF8?style=for-the-badge&logo=daisyui&logoColor=white" />

<br/><br/>

| 📝 Interactive Exams | ⏱️ Timed Questions | 📊 Instant Results | 🔍 Answer Review |
|:---:|:---:|:---:|:---:|

</div>

---

## 📌 About The Project

**Eduvance – Online Examination System** is a frontend-based web application designed to provide an interactive online examination experience.

The application allows users to create accounts, log in, take timed examinations, view their scores, and review their answers after completing an exam.

The examination consists of **10 mixed questions** with a **one-minute countdown timer**, interactive question navigation, and the ability to mark questions for later review.

The entire application runs in the browser and uses **LocalStorage** to maintain user information, examination progress, answers, and results.

> 💡 **Project Note:** Eduvance is currently a frontend-only learning project. It does not use a backend, real database, or external API.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🏠 Home Page
- Introduction to Eduvance.
- Navigation to Login and Sign Up.
- Light and Dark Mode.
- Responsive interface.

</td>
<td width="50%">

### 🔐 Authentication
- User Registration.
- User Login.
- Input Validation.
- Instant Validation Feedback.
- LocalStorage User Management.

</td>
</tr>
<tr>
<td width="50%">

### 📝 Examination System
- 10 Mixed Questions.
- One-Minute Countdown.
- Question Navigation.
- Answer Selection.
- Mark Questions for Review.

</td>
<td width="50%">

### 📊 Results & Review
- Automatic Score Calculation.
- Circular Score Percentage.
- Performance Grades.
- Correct and Incorrect Answers.
- Unanswered Question Indicators.

</td>
</tr>
</table>

---

## 🧭 Application Pages

| Page | Description | Main Functionality |
|:---|:---|:---|
| 🏠 Home | Main landing page | Introduction, theme switching, and navigation. |
| 📝 Sign Up | Registration page | Create an account with input validation. |
| 🔐 Log In | Authentication page | Sign in using saved credentials. |
| ⏱️ Exam Session | Examination interface | Answer questions, navigate, and track remaining time. |
| ⚠️ Time Up | Time expiration dialog | Automatically finish the examination when time runs out. |
| 🏆 Results | Results page | Display score, percentage, and performance grade. |
| 🔍 Review Answers | Answer review page | Review correct, incorrect, and unanswered questions. |

---

## 🔄 How It Works

The application follows a simple examination workflow:

```mermaid
flowchart TD
    A([🎓 Start]) --> B[🏠 Home Page]
    B --> C{Has an Account?}

    C -->|No| D[📝 Sign Up]
    D --> E[💾 Save User in LocalStorage]

    C -->|Yes| F[🔐 Log In]
    E --> F

    F --> G[⏱️ Start Exam]
    G --> H[📝 Answer 10 Questions]

    H --> I{Time Remaining?}
    I -->|Yes| J[➡️ Navigate Between Questions]
    J --> H

    I -->|No| K[⚠️ Time Up]
    H --> L[📊 Calculate Score]
    K --> L

    L --> M[🏆 Results]
    M --> N[🔍 Review Answers]
    N --> O([End])

    style A fill:#091228,color:#FFF2EF,stroke:#F7A5A5
    style M fill:#F7A5A5,color:#091228,stroke:#091228
    style O fill:#FFDBB6,color:#091228,stroke:#091228
```

### 📝 Examination Experience

During the examination, users can:

- Answer a set of 10 mixed questions.
- Select an answer for each question.
- Move between questions.
- Mark questions for review.
- Monitor the remaining time.
- Automatically submit the exam when the timer expires.

### ⏱️ Time Management

The examination includes a one-minute countdown timer.

When the timer reaches zero, a Time Up dialog appears and the examination result is calculated automatically.

### 🏆 Results & Performance

After completing the examination, the Results page displays:

- Total score.
- Percentage.
- Circular progress indicator.
- Performance grade based on the achieved percentage.

### 🔍 Answer Review

The Review Answers page provides visual feedback:

| Indicator | Meaning |
|:---|:---|
| 🟢 Green | Correct answer |
| 🔴 Red | Incorrect answer |
| 🟡 Yellow | Unanswered question |

This helps users understand their performance and identify questions that need further attention.

---

## 🛠️ Technology Stack

<div align="center">

| Technology | Purpose |
|:---|:---|
| <img src="https://cdn.simpleicons.org/html5/E34F26" width="22"/> **HTML5** | Page structure and navigation |
| <img src="https://cdn.simpleicons.org/css3/1572B6" width="22"/> **CSS3** | Styling, colors, and CSS variables |
| <img src="https://cdn.simpleicons.org/javascript/F7DF1E" width="22"/> **JavaScript** | Application logic and exam management |
| <img src="https://cdn.simpleicons.org/tailwindcss/06B6D4" width="22"/> **Tailwind CSS** | Responsive utility-based styling |
| <img src="https://cdn.simpleicons.org/daisyui/5A0EF8" width="22"/> **DaisyUI** | UI components |
| **LocalStorage** | Browser-based data persistence |
| **Google Fonts** | Poppins and Tajawal typography |
| **npm** | Package management |

</div>

### Frontend Technologies

- **HTML5:** Builds the application pages and their structure.
- **CSS3:** Provides visual styling, CSS variables, and theme customization.
- **JavaScript:** Handles authentication validation, examination logic, timer management, score calculation, and answer review.
- **Tailwind CSS:** Provides responsive utility classes through CDN.
- **DaisyUI:** Provides ready-to-use interface components.
- **Google Fonts:** Uses Poppins and Tajawal for English and Arabic interfaces.

---

## 🎨 Design System

Eduvance uses a visual identity based on navy, peach, and warm yellow tones.

### Primary Colors

| Color | Hex Code | Usage |
|:---|:---|:---|
| <img src="https://placehold.co/20x20/091228/091228.png" width="20"/> Navy | `#091228` | Buttons, headings, and dark theme |
| <img src="https://placehold.co/20x20/F7A5A5/F7A5A5.png" width="20"/> Peach | `#F7A5A5` | Secondary color and highlights |
| <img src="https://placehold.co/20x20/FFDBB6/FFDBB6.png" width="20"/> Yellow | `#FFDBB6` | Background elements and emphasis |
| <img src="https://placehold.co/20x20/FFF2EF/FFF2EF.png" width="20"/> Background | `#FFF2EF` | Light theme background |
| <img src="https://placehold.co/20x20/F6F09F/F6F09F.png" width="20"/> Logo Yellow | `#F6F09F` | Logo accent |
| <img src="https://placehold.co/20x20/FFC284/FFC284.png" width="20"/> Orange | `#FFC284` | Additional highlights |
| <img src="https://placehold.co/20x20/B7E5CD/B7E5CD.png" width="20"/> Light Green | `#B7E5CD` | Success-related elements |
| <img src="https://placehold.co/20x20/FBECDC/FBECDC.png" width="20"/> Beige | `#FBECDC` | Soft backgrounds |
| <img src="https://placehold.co/20x20/C1C1C1/C1C1C1.png" width="20"/> Gray | `#C1C1C1EE` | Neutral elements |

### Feedback Colors

| State | Color | Hex Code |
|:---|:---|:---|
| ✅ Success | Green | `#48A111` |
| ⚠️ Warning | Yellow | `#FFC300` |
| ❌ Error | Red | `#FF0000` / `#E00909` |

### Typography

| Font | Usage |
|:---|:---|
| Poppins | English interface |
| Tajawal | Arabic interface |

---

## 📁 Project Structure

The project is organized into separate folders for pages, styling, scripts, and visual assets.

```text
Examination-System/
│
├── 📄 index.html
│
├── 📁 HTML/
│   ├── 📝 Sign Up Page
│   ├── 🔐 Login Page
│   ├── ⏱️ Exam Session
│   ├── 🏆 Results Page
│   └── 🔍 Review Answers
│
├── 📁 CSS/
│   ├── 🎨 Page Styles
│   ├── 🌈 Color Variables
│   └── 🌓 Theme Styles
│
├── 📁 JS/
│   ├── 🔐 Authentication Logic
│   ├── 📝 Exam Management
│   ├── ⏱️ Timer Logic
│   ├── 📊 Score Calculation
│   └── 🔍 Answer Review
│
├── 📁 images/
│   ├── 🖼️ Logos
│   ├── 🌄 Backgrounds
│   ├── 🎨 Visual Assets
│   └── 🔗 Social Media Icons
│
├── 📄 tailwind.config.js
└── 📄 package.json
```

### Main Files & Directories

| File / Folder | Responsibility |
|:---|:---|
| `index.html` | Redirects visitors to the home page. |
| `HTML/` | Contains application pages. |
| `CSS/` | Contains styling and visual customization. |
| `JS/` | Contains application logic and interactions. |
| `images/` | Stores logos, backgrounds, and other visual assets. |
| `tailwind.config.js` | Tailwind and DaisyUI configuration. |
| `package.json` | Project dependencies and npm configuration. |

---

## 💾 Data Management

The application uses the browser's **LocalStorage** instead of a backend database.

### Stored Data

| Key | Description |
|:---|:---|
| `users` | Registered user information. |
| `currentUser` | Currently logged-in user. |
| Exam-related storage | Current exam questions and answers. |
| Result-related storage | Score, answers, and examination status. |

### Authentication Flow

When a user creates an account:

1. The application validates the registration form.
2. The new user is added to the `users` array in LocalStorage.
3. The user can log in using the saved email and password.
4. The current user information is stored in `currentUser`.

### Examination Data Flow

After the examination:

1. The displayed questions and selected answers are saved.
2. The score is calculated.
3. The examination result and status are stored.
4. The Results page displays the final performance.
5. The Review Answers page displays the answer evaluation.

> ⚠️ **Important Security Note:** Passwords are currently stored as plain text in the browser's LocalStorage. This implementation is for learning and experimentation only and must not be used for sensitive accounts or production authentication.

---

## 🚀 Getting Started

### 📋 Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- npm
- A modern web browser.
- A code editor such as [Visual Studio Code](https://code.visualstudio.com/).

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/esraahamada260/Examination-System.git
```

### 2️⃣ Navigate to the Project Directory

```bash
cd Examination-System
```

### 3️⃣ Install Dependencies

```bash
npm install
```

### 4️⃣ Run the Application

Open the `index.html` file in your browser.

You can also use the **Live Server** extension in Visual Studio Code for local development.

> The project does not currently have a backend server or database that needs to be started.

---

## ⚠️ Current Limitations

The current implementation is a browser-based prototype. The following areas need improvement before production use.

| Area | Current Status | Recommended Improvement |
|:---|:---|:---|
| 🔐 Authentication | Browser-based login | Implement backend authentication. |
| 🔒 Password Security | Plain-text LocalStorage storage | Use secure server-side password hashing. |
| 🗄️ Database | LocalStorage only | Integrate a real database. |
| 🌐 Backend | Not available | Build a dedicated backend API. |
| 🛡️ Authorization | No secure server-side roles | Implement server-side authorization. |
| 📝 Exam Questions | Browser-managed | Store and retrieve questions securely. |
| 📊 Results | Stored locally | Persist results in a backend database. |
| 🚀 Deployment | No published release | Prepare and publish a production build. |

---

## 🔮 Future Improvements

Potential enhancements for future versions:

- [ ] Develop a backend API.
- [ ] Integrate a real database.
- [ ] Implement secure authentication and authorization.
- [ ] Hash passwords securely.
- [ ] Add an Admin Dashboard.
- [ ] Allow administrators to manage questions.
- [ ] Add multiple examination categories.
- [ ] Store examination history for each user.
- [ ] Add more detailed performance analytics.
- [ ] Expand responsive and accessibility improvements.
- [ ] Add automated tests.

---

## 👩‍💻 Author

<div align="center">

### Esraa Hamada

**Junior Full-Stack .NET Developer**

<a href="https://github.com/esraahamada260">
<img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="https://www.linkedin.com/in/esraa-hamada-3494b6245/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

</div>

---

<div align="center">

### 🎓 EDUVANCE

**Learn · Practice · Evaluate · Improve**

<sub>Designed and developed with HTML, CSS, and JavaScript.</sub>

</div>
