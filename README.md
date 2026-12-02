# School Management System — Project Showcase

<p align="center">
  <strong>A full-stack school platform for everyday academic, administrative, and parent-facing workflows.</strong>
</p>

<p align="center">
  <a href="https://schoolmanangementbykabeer.netlify.app/"><strong>🌐 Open Live Website</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/kabeerul-ali/Schoole-manage-ment"><strong>💻 View Application Source</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/kabeerul-ali/Schoole-manage-ment/releases/download/v1.1.0/app-release.apk"><strong>📱 Download Android App v1.1.0 (APK)</strong></a>
</p>

<p align="center">
  <strong>Choose your language / Apni language chunein</strong><br />
  <a href="#english">🇬🇧 English</a>
  &nbsp; | &nbsp;
  <a href="#hindi-hinglish">🇮🇳 हिंदी (Hinglish)</a>
</p>

---

<a id="english"></a>

# 🇬🇧 English

## About the Project

The **School Management System** is a full-stack web application designed to bring school administration, classroom operations, academic records, and parent communication into one place.

It provides separate, permission-controlled workspaces for school roles and a public website where families can learn about the school and securely access eligible student information.

**Live website:** [schoolmanangementbykabeer.netlify.app](https://schoolmanangementbykabeer.netlify.app/)  
**Application source code:** [kabeerul-ali/Schoole-manage-ment](https://github.com/kabeerul-ali/Schoole-manage-ment)

## Android App (Version 1.1.0)

The project also includes a native Android application for staff and public users.

<p align="center">
  <a href="https://github.com/kabeerul-ali/Schoole-manage-ment/releases/download/v1.1.0/app-release.apk"><strong>⬇️ Download Green Valley Public School Android App (APK)</strong></a>
</p>

- **Current release:** v1.1.0
- **Package:** Android APK (11.9 MB)
- **Includes:** Public school portal, staff sign-in, role-based dashboards, and the available school workflows for attendance, students, fees, examinations, and results.
- **Install:** Download the APK on an Android phone, open the downloaded file, allow installation from that source if Android asks, and follow the installer.
- **Updates:** Check the [GitHub Releases page](https://github.com/kabeerul-ali/Schoole-manage-ment/releases) for future versions.

> Android may display a security prompt when installing an APK downloaded outside Google Play. Install only if you trust the source and have verified the release.

## Highlights

- Role-based dashboards for Administrator, Headmaster, Teacher, Examiner, Accountant, and Admission Staff.
- Daily class- and section-wise attendance recording.
- Attendance history with date, month, year, class, and section filters where available to the signed-in role.
- Parent-facing student performance portal for verified access to examination results and monthly attendance.
- Examination scheduling and subject-wise result management.
- Student, faculty, class, facility, gallery, event, admission enquiry, and fee workflows.
- Public school website with school information and upcoming examinations.
- Responsive web interface for desktop and mobile screens.

## Parent & Student Portal

Parents can use the **Check Student Performance** section on the public website to view their child's academic information.

1. Open the live website and go to **Check Student Performance**.
2. Enter the student's admission number, date of birth, and class.
3. Complete verification.
4. View available examination results, including subject-wise marks and result details.
5. Open the attendance tab and choose a month and year to view the attendance record for that period.

The attendance record can show statuses such as **Present, Absent, On Leave, Inactive**, and **Not Marked Yet**, according to the available records. Student information is shown only after the verification flow succeeds.

## Role-Based Dashboards

| Role | Main areas and workflows |
|---|---|
| **Administrator** | Overview, student records, faculty, school management, attendance records, and results |
| **Headmaster** | Overview, students, attendance, results, classes, facilities, gallery, and events |
| **Teacher** | Assigned-class overview, today's attendance, attendance history, and result viewing |
| **Examiner** | Examination creation and management, subject schedules, marks entry, and result management |
| **Accountant** | Fee management, monthly fee records, and payment-status tracking |
| **Admission Staff** | Overview, student records, and admission enquiries |

Available actions depend on the user's assigned role and backend permissions.

## Main Features

### Attendance Management
- Teachers can load the roster for an assigned class and section.
- Attendance is marked student by student and submitted as a class/section record.
- The application checks whether attendance has already been submitted for that class and section for the day.
- Teachers can review attendance for their assigned classes.
- Administrator and Headmaster attendance views support record review and available class, section, date, month, year, and search filters.
- Parents can view their verified child's attendance by month and year in the public performance portal.

### Examination & Results
- Examiners can create, update, review, and delete examinations.
- Examinations include class, section, subject, exam date, and maximum marks.
- Results store subject-wise marks and can be reviewed by permitted school roles.
- Teachers can view results for their assigned classes.
- Parents can securely view available student results through the verification portal.
- Result views include printable/download-friendly result details where provided by the application.

### Student & School Administration
- Student records and class/section associations.
- Faculty records and school profile management.
- Class and section management.
- Facilities and school gallery management by the Headmaster role.
- School events and public-facing school information.

### Fees & Admissions
- Monthly student fee records and fee-status tracking for the Accountant role.
- Public admission enquiry submission.
- Admission Staff tools for reviewing enquiries and managing student records.

### Public Website
- School introduction and information.
- Facilities and gallery sections populated from school content.
- Upcoming examination information.
- Parent-facing student performance access.

## Screenshots

Screenshots will be placed in `media/screenshots/`. The filenames below are the agreed names to use when adding your screenshots. Until an image is uploaded, its preview will remain a placeholder.

### Administrator
| Screen | Screenshot |
|---|---|
| Administrator dashboard | ![Administrator dashboard](media/screenshots/administrator-dashboard.png) |
| Student management | ![Administrator student management](media/screenshots/administrator-students.png) |
| Faculty management | ![Administrator faculty management](media/screenshots/administrator-faculty.png) |
| School management | ![Administrator school management](media/screenshots/administrator-school-management.png) |
| Attendance records | ![Administrator attendance](media/screenshots/administrator-attendance.png) |
| Results | ![Administrator results](media/screenshots/administrator-results.png) |

### Headmaster
| Screen | Screenshot |
|---|---|
| Headmaster dashboard | ![Headmaster dashboard](media/screenshots/headmaster-dashboard.png) |
| Students | ![Headmaster students](media/screenshots/headmaster-students.png) |
| Attendance | ![Headmaster attendance](media/screenshots/headmaster-attendance.png) |
| Results | ![Headmaster results](media/screenshots/headmaster-results.png) |
| Classes | ![Headmaster classes](media/screenshots/headmaster-classes.png) |
| Facilities | ![Headmaster facilities](media/screenshots/headmaster-facilities.png) |
| Gallery | ![Headmaster gallery](media/screenshots/headmaster-gallery.png) |
| Events | ![Headmaster events](media/screenshots/headmaster-events.png) |

### Teacher
| Screen | Screenshot |
|---|---|
| Teacher dashboard | ![Teacher dashboard](media/screenshots/teacher-dashboard.png) |
| Today's attendance | ![Teacher today's attendance](media/screenshots/teacher-today-attendance.png) |
| Attendance view | ![Teacher attendance view](media/screenshots/teacher-attendance-view.png) |
| Result view | ![Teacher result view](media/screenshots/teacher-result-view.png) |

### Examiner
| Screen | Screenshot |
|---|---|
| Examiner dashboard | ![Examiner dashboard](media/screenshots/examiner-dashboard.png) |
| Exam management | ![Examiner exams](media/screenshots/examiner-exams.png) |
| Result management | ![Examiner results](media/screenshots/examiner-results.png) |

### Accountant & Admission Staff
| Screen | Screenshot |
|---|---|
| Accountant dashboard | ![Accountant dashboard](media/screenshots/accountant-dashboard.png) |
| Fee management | ![Accountant fee management](media/screenshots/accountant-fee-management.png) |
| Admission Staff dashboard | ![Admission Staff dashboard](media/screenshots/admission-staff-dashboard.png) |
| Student records | ![Admission Staff students](media/screenshots/admission-students.png) |
| Admission enquiries | ![Admission queries](media/screenshots/admission-queries.png) |

### Public Website & Parent Portal
| Screen | Screenshot |
|---|---|
| Public homepage | ![Public homepage](media/screenshots/public-homepage.png) |
| Upcoming examinations | ![Upcoming exams](media/screenshots/public-upcoming-exams.png) |
| Parent verification form | ![Parent verification](media/screenshots/parent-student-performance-verification.png) |
| Student examination results | ![Parent student results](media/screenshots/parent-student-results.png) |
| Monthly attendance record | ![Parent monthly attendance](media/screenshots/parent-student-monthly-attendance.png) |

See [media/README.md](media/README.md) for the full image checklist and safe-upload instructions.

## Technology Stack

- **Frontend:** React, Vite, React Router, Axios, Lucide React, Recharts, CSS.
- **Backend:** Node.js, Express, MongoDB, Mongoose.
- **Security and validation:** JWT-based authentication, role/permission middleware, request validation, and protected student-performance verification.
- **Deployment:** Netlify frontend, backend hosting, and MongoDB Atlas database services.

## Application Architecture

The application is organized into frontend feature modules and a modular backend.

```text
School Management System
├── frontend/
│   └── src/
│       ├── app/             # Application and route setup
│       ├── components/      # Shared UI and protected layouts
│       ├── context/         # Authentication context
│       ├── features/
│       │   ├── auth/
│       │   ├── dashboard/   # Role-specific dashboards
│       │   └── public/      # Public website and parent portal
│       ├── services/        # API service layer
│       └── styles/
└── backend/
    └── src/
        ├── config/
        ├── middleware/
        ├── modules/         # Domain-based routes/controllers/services/models
        └── utils/
```

## Local Development

The showcase repository contains project documentation and media. The application source is maintained separately.

```bash
git clone https://github.com/kabeerul-ali/Schoole-manage-ment.git
cd Schoole-manage-ment
```

Frontend development:

```bash
cd frontend
npm install
npm run dev
```

For backend development, follow the environment variable examples and scripts in `backend/package.json` and `backend/README.md`. Configure local secrets in environment files and never commit production credentials.

## Security & Privacy

- Backend authorization is responsible for enforcing role permissions.
- Parent/student performance access requires student verification.
- Do not upload real student names, admission numbers, dates of birth, parent contact details, or identifiable academic records in screenshots.
- Use demo data or blur/redact every identifying field before uploading images or videos.
- Never publish passwords, access tokens, API keys, database connection strings, or private environment files.
- A public demo is for demonstration only; do not enter sensitive personal information.

## Project Links

- **Live website:** https://schoolmanangementbykabeer.netlify.app/
- **Android APK (v1.1.0):** https://github.com/kabeerul-ali/Schoole-manage-ment/releases/download/v1.1.0/app-release.apk
- **All releases:** https://github.com/kabeerul-ali/Schoole-manage-ment/releases
- **Application source:** https://github.com/kabeerul-ali/Schoole-manage-ment
- **Showcase repository:** https://github.com/kabeerul-ali/School-ManangeMent-ShowCase
- **Developer:** [Kabeerul Ali](https://github.com/kabeerul-ali)

---

<a id="hindi-hinglish"></a>

# 🇮🇳 हिंदी (Hinglish)

## Project ke baare mein

**School Management System** ek full-stack web application hai jiska purpose school ke daily administrative kaam, students ke academic records, attendance, examinations, fees aur parents ke saath communication ko ek hi platform par manage karna hai.

Isme har staff role ke liye alag dashboard aur permissions hain. Saath hi ek public school website hai jahan parents school ki information dekh sakte hain aur verification ke baad apne bachche ka performance check kar sakte hain.

**Live Website:** [schoolmanangementbykabeer.netlify.app](https://schoolmanangementbykabeer.netlify.app/)  
**Application Source Code:** [Schoole-manage-ment](https://github.com/kabeerul-ali/Schoole-manage-ment)

## Android App Download (Version 1.1.0)

School Management System ka Android app bhi available hai. Aap ise neeche diye gaye official GitHub link se download kar sakte hain.

<p align="center">
  <a href="https://github.com/kabeerul-ali/Schoole-manage-ment/releases/download/v1.1.0/app-release.apk"><strong>📱 Android App Download Karein (APK)</strong></a>
</p>

- **Version:** v1.1.0
- **File:** `app-release.apk` (11.9 MB)
- **Features:** Public School Portal, Staff Login, role-wise dashboards aur available attendance, students, fees, exams aur results workflows.
- **Install kaise karein:** Android phone par APK download karein, file open karein, agar prompt aaye to us source se installation allow karein, phir Install par tap karein.
- **Future updates:** [GitHub Releases](https://github.com/kabeerul-ali/Schoole-manage-ment/releases) page check karein.

> APK ko sirf official release link se download karein. Android installation ke waqt security prompt dikha sakta hai.

## Project ki khaas baatein

- Administrator, Headmaster, Teacher, Examiner, Accountant aur Admission Staff ke separate dashboards.
- Teachers ke liye daily class aur section-wise attendance marking.
- Attendance records ko available filters ke through dekhna.
- Parents apne bachche ke results aur monthly attendance securely check kar sakte hain.
- Exams create aur manage karna, subject-wise marks aur results maintain karna.
- Students, faculty, classes, facilities, gallery, events aur admission enquiries manage karna.
- Accountant ke liye monthly fees aur payment status tracking.
- Public school website aur upcoming examinations section.
- Desktop aur mobile-friendly interface.

## Parents apne bachche ka Attendance aur Result kaise dekhen?

Public website par **Check Student Performance** ka option diya gaya hai.

1. Live website open karein aur **Check Student Performance** section par jaayein.
2. Student ka Admission Number, Date of Birth aur Class enter karein.
3. Verification complete karein.
4. **Results** section mein available examination results dekhein.
5. **Attendance** tab open karke month aur year select karein.
6. Selected month ka attendance record aur available status check karein.

Attendance mein **Present, Absent, On Leave, Inactive** aur **Not Marked Yet** jaise status dikh sakte hain, jo available records par depend karte hain.

Student ki personal information verification successful hone ke baad hi show hoti hai.

## Role-wise Dashboard aur Features

| Role | Dashboard mein kya kar sakte hain |
|---|---|
| **Administrator** | Overview, Students, Faculty, School Management, Attendance aur Results |
| **Headmaster** | Overview, Students, Attendance, Results, Classes, Facilities, Gallery aur Events |
| **Teacher** | Assigned classes, Today Attendance, Attendance View aur Result View |
| **Examiner** | Exams create/update/delete karna, subject schedule aur marks/results manage karna |
| **Accountant** | Monthly Fee Management aur payment status track karna |
| **Admission Staff** | Student records aur Admission Queries manage karna |

Har user ko wahi actions milte hain jo uske role aur backend permissions mein allowed hain.

## Main Functionalities

### 1. Daily Attendance Management
- Teacher apni assigned class aur section ka student roster load kar sakta hai.
- Har student ka attendance status select kiya ja sakta hai.
- Puri class/section ki attendance ek saath submit hoti hai.
- System check karta hai ki us class aur section ki aaj ki attendance pehle submit to nahi ho chuki.
- Teacher apni assigned classes ke attendance records dekh sakta hai.
- Administrator aur Headmaster attendance records ko available class, section, date, month, year aur search filters ke saath review kar sakte hain.
- Parents verification ke baad apne bachche ki monthly attendance dekh sakte hain.

### 2. Examination aur Result Management
- Examiner naye exams create kar sakta hai.
- Existing exams update, review aur delete kar sakta hai.
- Exam mein class, section, subject, exam date aur maximum marks manage hote hain.
- Student ke subject-wise marks aur result records maintain hote hain.
- Teacher apni assigned classes ke results dekh sakta hai.
- Parents verification ke baad apne bachche ke available results check kar sakte hain.
- Result details ko print/download-friendly format mein dekhne ka option bhi available hai, jahan application support karti hai.

### 3. Student aur School Management
- Student records aur class/section mapping.
- Faculty records aur school profile management.
- Classes aur sections manage karna.
- Headmaster ke through facilities aur school gallery manage karna.
- School events aur public website par school information show karna.

### 4. Fees aur Admission
- Accountant monthly student fee records aur payment status track kar sakta hai.
- Public website se parents admission enquiry submit kar sakte hain.
- Admission Staff admission enquiries review kar sakta hai aur student records manage kar sakta hai.

### 5. Public School Website
- School introduction aur information.
- Facilities aur gallery.
- Upcoming examinations.
- Parents ke liye Student Performance Portal.

## Screenshots / Dashboard Images

Saare screenshots `media/screenshots/` folder mein add honge. Neeche diye gaye exact filenames se images save karna. Image upload hone ke baad README mein automatically uska preview show hoga.

### Administrator
| Screen | Image |
|---|---|
| Administrator Dashboard | ![Administrator dashboard](media/screenshots/administrator-dashboard.png) |
| Student Management | ![Administrator students](media/screenshots/administrator-students.png) |
| Faculty Management | ![Administrator faculty](media/screenshots/administrator-faculty.png) |
| School Management | ![Administrator school](media/screenshots/administrator-school-management.png) |
| Attendance | ![Administrator attendance](media/screenshots/administrator-attendance.png) |
| Results | ![Administrator results](media/screenshots/administrator-results.png) |

### Headmaster
| Screen | Image |
|---|---|
| Headmaster Dashboard | ![Headmaster dashboard](media/screenshots/headmaster-dashboard.png) |
| Students | ![Headmaster students](media/screenshots/headmaster-students.png) |
| Attendance | ![Headmaster attendance](media/screenshots/headmaster-attendance.png) |
| Results | ![Headmaster results](media/screenshots/headmaster-results.png) |
| Classes | ![Headmaster classes](media/screenshots/headmaster-classes.png) |
| Facilities | ![Headmaster facilities](media/screenshots/headmaster-facilities.png) |
| Gallery | ![Headmaster gallery](media/screenshots/headmaster-gallery.png) |
| Events | ![Headmaster events](media/screenshots/headmaster-events.png) |

### Teacher
| Screen | Image |
|---|---|
| Teacher Dashboard | ![Teacher dashboard](media/screenshots/teacher-dashboard.png) |
| Today Attendance | ![Teacher today attendance](media/screenshots/teacher-today-attendance.png) |
| Attendance View | ![Teacher attendance view](media/screenshots/teacher-attendance-view.png) |
| Result View | ![Teacher result view](media/screenshots/teacher-result-view.png) |

### Examiner
| Screen | Image |
|---|---|
| Examiner Dashboard | ![Examiner dashboard](media/screenshots/examiner-dashboard.png) |
| Exam Management | ![Examiner exams](media/screenshots/examiner-exams.png) |
| Result Management | ![Examiner results](media/screenshots/examiner-results.png) |

### Accountant aur Admission Staff
| Screen | Image |
|---|---|
| Accountant Dashboard | ![Accountant dashboard](media/screenshots/accountant-dashboard.png) |
| Fee Management | ![Accountant fees](media/screenshots/accountant-fee-management.png) |
| Admission Staff Dashboard | ![Admission staff dashboard](media/screenshots/admission-staff-dashboard.png) |
| Student Records | ![Admission students](media/screenshots/admission-students.png) |
| Admission Queries | ![Admission queries](media/screenshots/admission-queries.png) |

### Public Website aur Parent Portal
| Screen | Image |
|---|---|
| Public Homepage | ![Public homepage](media/screenshots/public-homepage.png) |
| Upcoming Exams | ![Upcoming exams](media/screenshots/public-upcoming-exams.png) |
| Parent Verification Form | ![Parent verification](media/screenshots/parent-student-performance-verification.png) |
| Student Results | ![Parent results](media/screenshots/parent-student-results.png) |
| Monthly Attendance | ![Parent monthly attendance](media/screenshots/parent-student-monthly-attendance.png) |

Image upload karne ke rules aur checklist ke liye [media/README.md](media/README.md) dekhein.

## Technology Stack

- **Frontend:** React, Vite, React Router, Axios, Lucide React, Recharts aur CSS.
- **Backend:** Node.js, Express, MongoDB aur Mongoose.
- **Security:** JWT authentication, role-based permissions, request validation aur protected student verification.
- **Deployment:** Netlify frontend, backend hosting aur MongoDB Atlas database services.

## Project Structure

```text
School Management System
├── frontend/
│   └── src/
│       ├── app/             # Application aur routes
│       ├── components/      # Common UI components
│       ├── context/         # Authentication context
│       ├── features/
│       │   ├── auth/
│       │   ├── dashboard/   # Role-wise dashboards
│       │   └── public/      # Website aur parent portal
│       ├── services/        # API services
│       └── styles/
└── backend/
    └── src/
        ├── config/
        ├── middleware/
        ├── modules/         # Routes, controllers, services, models
        └── utils/
```

## Local Setup

Showcase repository mein documentation aur screenshots rahenge. Actual application ka source code alag repository mein maintain hota hai.

```bash
git clone https://github.com/kabeerul-ali/Schoole-manage-ment.git
cd Schoole-manage-ment
```

Frontend run karne ke liye:

```bash
cd frontend
npm install
npm run dev
```

Backend ke liye `backend/package.json`, `backend/README.md` aur environment example files follow karein. Production credentials ko kabhi GitHub par upload na karein.

## Security aur Privacy

- Role permissions backend par enforce hoti hain.
- Parent portal mein student details verify hone ke baad hi performance show hota hai.
- Screenshots mein real student names, admission numbers, date of birth, phone numbers, parent details ya identifiable marks visible na hon.
- Demo data use karein ya personal details ko blur/redact karein.
- Passwords, API keys, access tokens aur database URLs kabhi upload na karein.
- Live demo sirf demonstration ke liye hai; sensitive personal information enter na karein.

## Important Links

- **Live Website:** https://schoolmanangementbykabeer.netlify.app/
- **Android App Download (v1.1.0):** https://github.com/kabeerul-ali/Schoole-manage-ment/releases/download/v1.1.0/app-release.apk
- **All Releases:** https://github.com/kabeerul-ali/Schoole-manage-ment/releases
- **Application Source:** https://github.com/kabeerul-ali/Schoole-manage-ment
- **Showcase Repository:** https://github.com/kabeerul-ali/School-ManangeMent-ShowCase
- **Developer:** [Kabeerul Ali](https://github.com/kabeerul-ali)

---

<p align="center">
  <a href="#english">🇬🇧 English</a> &nbsp; | &nbsp;
  <a href="#hindi-hinglish">🇮🇳 हिंदी (Hinglish)</a>
</p>

<p align="center"><sub>School Management System · Project Showcase</sub></p>
