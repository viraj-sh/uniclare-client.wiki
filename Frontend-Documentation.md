## Overview

This frontend provides a student-facing user interface for:

* Logging in using **phone number and password**
* Resetting password using **OTP sent to registered mobile number**
* Viewing and editing student profile details
* Viewing all examination results
* Viewing **detailed results** for each exam
* Printing / downloading examination results
* Viewing notifications
* Viewing **practical and theory exam timetables**
* Logging out

It is designed to work **exclusively with the [uniclare-api](https://github.com/viraj-sh/uniclare-client/wiki/API-Documentation)** _*included in the [uniclare-client](https://github.com/viraj-sh/uniclare-client)._
> **The frontend will not function independently without the API.**

---

## Pages

### 1. Login Page

* Users log in using **registered phone number and password**
* Option to **reset password**:

  * Enter phone number
  * Receive OTP on mobile
  * Set a new password
* Successful login redirects to the **Profile Page**

---

### 2. Results Page

* Displays a list of **all available exam results**
* Each result card shows:

  * **Semester** (e.g., IV Semester)
  * **Exam Session** (e.g., JUNE 2025)
  * **Result Date**
  * **Status** (e.g., Fail, Promoted)
  * **MC Number**
* Each result includes a **View** button it redirects to the detailed result.

---

### 3. Detailed Result Page

* Opens when the **View** button is clicked
* Displays **complete academic result details**, including:

#### Student & Exam Information

* Student Name
* Registration Number
* College Name
* Program & Semester
* Exam Session
* Result Date

#### Performance Summary

* SGPA
* CGPA
* Percentage (if available)
* Total Credits
* Final Result Status

#### Subject-wise Marks Table

For each subject:

* Subject Name
* Type (Theory / Practical)
* End Semester Marks
* Internal Assessment Marks
* Viva Marks (if applicable)
* Total Marks
* Credit Hours
* Grade Points
* Credit Points
* Grade
* Remarks (Pass / Fail)

#### Additional Information

* Revaluation Date
* Re-totaling Date
* Provisional Certificate Date
* Warnings if any subject is marked **Fail**

#### Actions

* **Back to Results**
* **Print / Download Result**

---

### 4. Profile Page

Displays full student profile information:

* Name
* Program
* Institute
* Registration Number
* Father’s Name
* Mother’s Name
* Category
* Degree ID
* College ID
* Exam Session
* Student Mobile Number
* Parent Mobile Number
* Email Address
* Fee Type

This page is **read-only**.

---

### 5. Edit Profile Page

* Allows editing **only the following fields**:

  * Father’s Name
  * Mother’s Name
  * ABC ID
* All other profile fields are locked
* Changes can be saved and are reflected in the Profile Page

---

### 6. Notifications Page

* Displays all student notifications
* Notifications may include:

  * Exam updates
  * Result announcements
  * Administrative messages

---

### 7. Timetable Page

* Displays **exam timetables**, if available:

  * Practical Exam Timetable
  * Theory Exam Timetable
* Current Semester Timetables are shown

---

### 8. Logout

* Logs the user out of the current session
* Redirects back to the **Login Page**

---

## Technical Details

* Communicates exclusively with the **uniclare-api**
* Session-based authentication (PHP session from upstream)
* Fully client-side rendered
* Frontend JS files are structured around API endpoints and features
* Printing and downloading results are handled client-side using fetched result data

---

## Preview

| Detailed Result                                      | Login                                           |
| :-------------------------------------------- | :-------------------------------------------- |
| <img src="https://raw.githubusercontent.com/viraj-sh/uniclare-client/refs/heads/main/.github/assets/preview_result_detailed.png" width="400"/> | <img src="https://raw.githubusercontent.com/viraj-sh/uniclare-client/refs/heads/main/.github/assets/preview_login.png" width="400"/> |

| Result List                                    | Profile                                         |
| :------------------------------------------- | :-------------------------------------------- |
| <img src="https://raw.githubusercontent.com/viraj-sh/uniclare-client/refs/heads/main/.github/assets/preview_results.png" width="400"/> | <img src="https://raw.githubusercontent.com/viraj-sh/uniclare-client/refs/heads/main/.github/assets/preview_profile.png" width="400"/> |
