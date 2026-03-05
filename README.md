# 📱 QR-Attendance Hub

A modern, secure attendance tracking system using dynamic QR codes. Built with Flask, this application enables teachers to generate time-sensitive QR codes and students to mark attendance by scanning them.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-2.0+-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## ✨ Features

### 👨‍🏫 For Teachers
- **Subject Management**: Create and manage multiple subjects
- **Session Creation**: Schedule class sessions with start/end times
- **Dynamic QR Codes**: Generate time-based one-time password (TOTP) QR codes that refresh every 10 seconds
- **Real-time Monitoring**: View live attendance as students scan
- **Analytics Dashboard**: Track attendance statistics and patterns
- **CSV Export**: Download attendance records for each session
- **Auto-expiry**: Sessions automatically expire after the scheduled end time

### 🎓 For Students
- **Quick Scanning**: Mark attendance by scanning QR codes with camera
- **Attendance History**: View complete attendance records
- **Subject-wise Analytics**: Track attendance percentage per subject
- **Real-time Updates**: Instant confirmation of attendance marking
- **Mobile Responsive**: Scan QR codes from any device

### 🔒 Security Features
- **Dynamic QR Codes**: TOTP-based codes that change every 10 seconds
- **Session Validation**: Prevents duplicate attendance and expired session scans
- **Password Hashing**: Secure password storage using PBKDF2-SHA256
- **Role-based Access**: Separate dashboards for teachers and students
- **Time-bound Sessions**: QR codes expire automatically after class ends

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step 1: Clone the Repository
```bash
git clone https://github.com/1jariom/QR_Attendence_Project.git
cd QR_Attendence_Project
```

### Step 2: Create Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install flask flask-sqlalchemy werkzeug qrcode pyotp pillow
```

### Step 4: Create Required Directories
```bash
mkdir -p static/images
```

### Step 5: Run the Application
```bash
python app.py
```

The application will be available at `http://127.0.0.1:5000`

## 📦 Dependencies

```
Flask==2.3.0
Flask-SQLAlchemy==3.0.5
Werkzeug==2.3.0
qrcode==7.4.2
pyotp==2.8.0
Pillow==10.0.0
```

## 🗂️ Project Structure

```
QR_Attendence_Project/
├── app.py                      # Main application file
├── attendance.db               # SQLite database (auto-generated)
├── static/
│   ├── css/
│   │   └── style.css          # Custom styles
│   └── images/                # QR code storage
├── templates/
│   ├── base.html              # Base template with navbar
│   ├── home.html              # Landing page
│   ├── login.html             # Login page
│   ├── signup.html            # Registration page
│   ├── teacher_dashboard.html # Teacher dashboard
│   ├── student_dashboard.html # Student dashboard
│   ├── add_subject.html       # Add subject form
│   ├── create_session.html    # Create session form
│   ├── qr_display.html        # QR code display page
│   ├── scan_qr.html           # QR scanner page
│   └── attendees_partial.html # Live attendees list
└── README.md                  # This file
```

## 💻 Usage Guide

### For Teachers

1. **Sign Up**
   - Navigate to Sign Up page
   - Enter email, name, password
   - Select "Teacher" as role
   - Click Sign Up

2. **Add Subjects**
   - Go to Dashboard
   - Click "Add New" in Subjects section
   - Enter subject name (e.g., "Mathematics")
   - Submit

3. **Create Session**
   - Click "Create New" in Sessions section
   - Select subject, date, start time, and end time
   - Submit to create session

4. **Generate QR Code**
   - Click QR icon next to session
   - Display QR code on projector/screen
   - QR refreshes every 10 seconds automatically
   - Monitor live attendance as students scan

5. **Export Attendance**
   - Click download icon next to session
   - CSV file downloads with student names and scan times

### For Students

1. **Sign Up**
   - Navigate to Sign Up page
   - Enter email, name, password
   - Select "Student" as role
   - Click Sign Up

2. **Mark Attendance**
   - Click "Scan QR Now" button
   - Allow camera access
   - Point camera at teacher's QR code
   - Wait for confirmation message

3. **View History**
   - Check Dashboard for attendance records
   - Filter by subject or date
   - View attendance percentage per subject

## 🎨 UI Features

- **Modern Design**: Gradient backgrounds and smooth animations
- **Responsive Layout**: Works on desktop, tablet, and mobile
- **Dark Mode Footer**: Professional appearance
- **Interactive Cards**: Hover effects and transitions
- **Real-time Updates**: Live attendance counter
- **Role Badges**: Clear visual distinction between teachers and students
- **FontAwesome Icons**: Beautiful iconography throughout

## 🔧 Configuration

### Change Secret Key
Edit `app.py`:
```python
app.config['SECRET_KEY'] = 'your-unique-secret-key-here'
```

### Database Configuration
Default uses SQLite. To change database:
```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'your-database-uri'
```

### QR Code Settings
Adjust TOTP window in `app.py`:
```python
totp.verify(totp_code, valid_window=3)  # 3 = 90 seconds tolerance
```

## 🛡️ Security Best Practices

1. **Change the SECRET_KEY** before deployment
2. **Use HTTPS** in production
3. **Set strong password requirements**
4. **Regular database backups**
5. **Keep dependencies updated**

## 🐛 Troubleshooting

### QR Code Not Scanning
- Ensure good lighting
- Hold camera steady
- Check if session is still active
- Verify QR code is refreshing (check timer)

### Camera Access Denied
- Allow camera permissions in browser settings
- Try different browser (Chrome recommended)
- Check if another app is using camera

### Attendance Not Marking
- Verify session hasn't expired
- Check if already marked for this session
- Ensure QR code is current (not expired)

## 📱 Browser Compatibility

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.


## 🙏 Acknowledgments

- Flask framework for web development
- PyOTP for TOTP implementation
- QRCode library for QR generation
- Bootstrap 5 for responsive design
- FontAwesome for icons
- Chart.js for analytics visualization


## 🔮 Future Enhancements

- [ ] Email notifications for attendance reports
- [ ] Multi-language support
- [ ] Mobile app (iOS/Android)
- [ ] Biometric authentication
- [ ] Advanced analytics with graphs
- [ ] Bulk student import via CSV
- [ ] Attendance reminders
- [ ] Integration with LMS platforms

---git config --global credential.helper manager
