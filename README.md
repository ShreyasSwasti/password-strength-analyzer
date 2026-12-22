# 🔐 Password Strength Analyzer

A simple, interactive, and user-friendly web application that evaluates password strength and helps users create stronger, more secure passwords.

The Password Strength Analyzer checks password complexity in real time and provides suggestions to improve password security.

## 🚀 Features

- **Real-Time Password Analysis:** Evaluates password strength as you type.
- **Strength Indicator:** Displays password strength with a visual indicator.
- **Live Security Checklist:** Checks whether your password contains:
  - At least 8 characters
  - Uppercase letters
  - Lowercase letters
  - Numbers
  - Special characters
- **Crack-Time Estimation:** Provides an estimated time required to crack a password.
- **Password Suggestions:** Offers recommendations to improve password security.
- **Show/Hide Password:** Allows users to toggle password visibility.
- **Secure Password Generator:** Generates random passwords using the browser's cryptographically secure random number generator.
- **Responsive Design:** Works across desktop and mobile devices.

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- [zxcvbn](https://github.com/dropbox/zxcvbn) – Password strength estimation library.

## 📂 Project Structure

```text
password-strength-analyzer/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## 💻 How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/ShreyasSwasti/password-strength-analyzer.git
   ```

2. Open the project folder:

   ```bash
   cd password-strength-analyzer
   ```

3. Open `index.html` in your web browser.

You can also use the **Live Server** extension in Visual Studio Code to run the project.

## 🔒 Security Notes

- Password strength estimation is performed in the browser.
- The password generator uses the Web Crypto API (`crypto.getRandomValues()`).
- Passwords should not be reused across different websites.
- Avoid entering real or sensitive passwords into websites you do not trust.

## 🎯 Project Objective

The main objective of this project is to help users understand password security, identify weak passwords, and generate stronger passwords using modern web technologies.

## 👨‍💻 Author

**Shreyas Swasti**

GitHub: [@ShreyasSwasti](https://github.com/ShreyasSwasti)

## ⭐ Support

If you find this project useful, consider giving it a ⭐ on GitHub!

---

**Made with ❤️ to promote better password security.**
