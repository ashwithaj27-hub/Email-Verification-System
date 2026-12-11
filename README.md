# 📧 Email Verification System

## 📌 Project Overview

The **Email Verification System** is a web-based project designed to verify users' email addresses during registration.

When a user registers, the system sends a verification email containing a unique verification link or code. The account remains inactive until the user successfully completes the verification process.

## 🎯 Objectives

- Verify users' email addresses during registration.
- Prevent fake and invalid email registrations.
- Generate unique verification codes or tokens.
- Prevent unauthorized account activation.
- Provide secure and reliable email verification.
- Maintain user verification status in the database.

## ✨ Features

- User Registration
- Email Validation
- Verification Code Generation
- Email Verification
- Token Expiry Validation
- Invalid Link Detection
- Account Activation
- Verification Status Display

## 🛠️ Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Backend (proposed) | Python Flask / Django |
| Database | MySQL |
| Email Service | SMTP |
| Programming Example | Java, Jakarta Mail |
| IDE | Visual Studio Code |
| Version Control | Git and GitHub |

## ⚙️ Working Process

1. User enters registration details.
2. System validates the user information.
3. A new account is created with pending status.
4. A unique verification credential is generated.
5. Verification email is sent to the registered email address.
6. User opens the verification link or enters the code.
7. System validates the verification credential.
8. If valid, the account is activated.
9. A success message is displayed.

## 🗄️ Database Design

### Users Table
- User ID
- Name
- Email
- Password Hash
- Verification Status
- Created At

### Verification Tokens Table
- Token ID
- User ID
- Token Hash
- Expiry Time
- Used At
- Created At

## 🧪 Testing

The system considers the following test cases:

- Valid verification credential.
- Invalid verification credential.
- Expired verification credential.
- Already-used verification credential.
- Email service failure.
- Repeated verification requests.
- Database errors during verification.

### Sample Output

```text
Before: False
Result: Email verified successfully
After: True
Reuse: This link has already been used
```

## 🔒 Security Features

- Secure token generation.
- Token expiry validation.
- Prevention of token reuse.
- Password hashing.
- SMTP credential protection.
- HTTPS support for deployment.

## 🚀 Future Enhancements

- OTP-based email verification.
- Improved email delivery notifications.
- Multilingual email templates.
- Admin monitoring dashboard.
- Advanced security and fraud prevention.

## 🎓 Project Information

**Project Title:** Email Verification System

**Institution:** Vasireddy Venkatadri International Technological University (VVITU)

**Department:** Computer Science and Engineering

## 📌 Conclusion

The Email Verification System provides a simple and organized method of confirming access to a registered email address. It helps reduce incorrect registrations and ensures that accounts are not activated before successful email verification.

This project demonstrates important Software Engineering concepts, including requirement analysis, planning, system modeling, construction, testing, and deployment.

---

⭐ **Developed as an Academic Software Engineering Project.**
