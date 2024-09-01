# Face Recognition Attendance System

## Table of Contents
- [Introduction](#introduction)
- [Technologies Used](#technologies-used)
- [Page Overview and Functionality](#page-overview-and-functionality)
  - [Home Page](#home-page)
  - [Login Page](#login-page)
  - [Admin Page](#admin-page)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)
- [Results](#results)

## Introduction
Welcome to the Face Recognition Attendance System Project! Developed during a Machine Learning Internship at Diffuse AI, this web application automates the attendance tracking process using facial recognition technology. It logs attendance details such as date, name, and time ("In" and "Out"), storing them in CSV files organized by date. Administrators can easily view these records through the Admin page.

## Technologies Used
- **HTML**: For web page structure.
- **CSS**: For styling.
- **JavaScript**: For client-side interactions.
- **Bootstrap**: For responsive design.
- **Python**: For server-side functionality.
- **Flask**: Web framework.
- **OpenCV**: For facial recognition.
- **Pandas**: For data processing.
- **CSV**: For data storage.

## Page Overview and Functionality

### Home Page
**Purpose:** Provides an overview of the day's attendance and allows staff to mark "Time In" and "Time Out."

**Features:**
- **Navigation Bar:** Displays the "DiffuseAi" logo and links to "Home" and "Admin."
- **Attendance Overview:** Summary of the day's attendance with options to record "Time In" and "Time Out."
- **Attendance Table:** Shows staff name, roll number, time in, and time out.
- **Add New User:** Form for adding new users with name and ID.

### Login Page
**Purpose:** Allows administrators to log in using their credentials.

**Features:**
- **Navigation Bar:** Same as Home Page, with links to "Home" and "Admin."
- **Login Form:** Input fields for admin name and password, with validation. Successful login redirects to Admin Page; otherwise, an error message is shown.

### Admin Page
**Purpose:** Enables administrators to view detailed attendance records.

**Features:**
- **Navigation Bar:** Includes "Home" and "Admin" links.
- **Attendance Records Table:** Displays detailed attendance data, including any missing "In" or "Out" times marked as "Not Available."

## Installation
To get the system up and running:

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/a1n13a1n13d4/REPO1.ANAND.Face_Dec_Rec.git
   cd attendance-system
   ```

2. **Install Dependencies:**
   Ensure Python is installed, then run:
   ```bash
   pip install face_recognition==1.3.0 dlib==19.22.1 cmake==3.20.0 Flask==2.3.2 OpenCV==4.7.0 NumPy==1.25.2 Pandas==2.0.3 scikit-learn==1.3.0 joblib==1.3.2 Werkzeug==2.3.4 Jinja2==3.1.2
   ```

3. **Run the Application:**
   Start Flask server:
   ```bash
   python app.py
   ```

4. **Access the Application:**
   Open your browser and navigate to `http://localhost:5000`.

## Usage
- **Mark Attendance:** On the Home Page, click "Time In" or "Time Out."
- **Add New User:** Use the "Add New User" form on the Home Page.
- **Admin Login:** Access the Admin Page through the Login Page.
- **View Attendance Records:** Check detailed records on the Admin Page.

## Contributing
We welcome contributions! To get involved:

1. **Fork the Repository:**
   ```bash
   git fork https://github.com/a1n13a1n13d4/REPO1.ANAND.Face_Dec_Rec.git
   ```

2. **Create a Branch:**
   ```bash
   git checkout -b feature-branch
   ```

3. **Make Changes:** Implement your features or fixes.

4. **Submit a Pull Request:**
   ```bash
   git add .
   git commit -m "Describe your changes"
   git push origin feature-branch
   ```
   Create a Pull Request on GitHub.

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contact
For inquiries or collaboration:

- **Email:** [sanand03072005@gmail.com](mailto:sanand03072005@gmail.com?subject=Inquiry%20About%20Attendance%20using%20Face%20Recognition%20Project&body=Hi%20Anand,%0A%0AI%20am%20interested%20in%20learning%20more%20about%20the%20Attendance%20using%20Face%20Recognition%20Projects%20you%20developed%20during%20your%20Machine%20Learning%20Internship%20at%20Diffuse%20AI.%20I%20have%20some%20questions%20and%20would%20like%20to%20discuss%20potential%20collaborations.%0A%0AThank%20you!%0A%0ABest%20regards,%0A[Your%20Name])
- **LinkedIn:** [Anand's LinkedIn Profile](https://www.linkedin.com/in/anands37/)

## Results
1. **Home Page:**
   ![Home Page](https://github.com/a1n13a1n13d4/REPO1.ANAND.Face_Dec_Rec/blob/main/1.Home%20Page.png)

2. **Login Page:**
   ![Login Page](https://github.com/a1n13a1n13d4/REPO1.ANAND.Face_Dec_Rec/blob/main/2.Login%20Page%20for%20Admin%20page.png)

3. **Admin Page:**
   ![Admin Page](https://github.com/a1n13a1n13d4/REPO1.ANAND.Face_Dec_Rec/blob/main/3.Admin%20Page.png)

