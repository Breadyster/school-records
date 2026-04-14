‎CREATE TABLE STUDENT (
    StudentID INT PRIMARY KEY AUTO_INCREMENT,
    LRN VARCHAR(20) UNIQUE NOT NULL,
    FullName VARCHAR(100) NOT NULL,
    MotherName VARCHAR(100),
    FatherName VARCHAR(100),
    GuardianName VARCHAR(100),
    Age INT CHECK (Age >= 0 AND Age <= 100),
    Sex ENUM('Male', 'Female', 'Other') NOT NULL,
    Birthdate DATE,
    PlaceOfBirthBarangay VARCHAR(100),
    PlaceOfBirthMunicipality VARCHAR(100),
    PlaceOfBirthProvince VARCHAR(100),
    PlaceOfBirthPostalCode VARCHAR(10),
    Religion VARCHAR(50),
    AddressBarangay VARCHAR(100),
    AddressMunicipality VARCHAR(100),
    AddressProvince VARCHAR(100),
    AddressPostalCode VARCHAR(10),
    EnrollmentStatus ENUM('Enrolled', 'Dropped', 'Transferred', 'Graduated') DEFAULT 'Enrolled',
    SchoolYear VARCHAR(20) NOT NULL
);

‎CREATE TABLE SUBJECT (
‎    SubjectID INT PRIMARY KEY AUTO_INCREMENT,
‎    SubjectName VARCHAR(100) NOT NULL,
‎    Units DECIMAL(3,1) CHECK (Units > 0),
‎    Department VARCHAR(50),
‎    SubjectCode VARCHAR(20) UNIQUE NOT NULL
‎);

CREATE TABLE TEACHER (
‎    TeacherID INT PRIMARY KEY AUTO_INCREMENT,
‎    ContactNumber VARCHAR(15),
‎    Department VARCHAR(50),
‎    Qualification VARCHAR(200),
‎    Sex ENUM('Male', 'Female', 'Other'),
‎    AddressBarangay VARCHAR(100),
‎    AddressMunicipality VARCHAR(100),
‎    AddressProvince VARCHAR(100),
‎    AddressPostalCode VARCHAR(10),
‎    FirstName VARCHAR(50) NOT NULL,
‎    MiddleName VARCHAR(50),
‎    LastName VARCHAR(50) NOT NULL
‎);

‎CREATE TABLE ADMIN (
‎    AdminID INT PRIMARY KEY AUTO_INCREMENT,
‎    AdminName VARCHAR(100) NOT NULL,
‎    FirstName VARCHAR(50) NOT NULL,
‎    MiddleName VARCHAR(50),
‎    LastName VARCHAR(50) NOT NULL,
‎    Username VARCHAR(50) UNIQUE NOT NULL,
‎    Password VARCHAR(255) NOT NULL,
‎    ContactNumber VARCHAR(15),
‎    EmailAddress VARCHAR(100) UNIQUE,
‎    Sex ENUM('Male', 'Female', 'Other'),
‎    Position VARCHAR(100),
‎    Department VARCHAR(50),
‎    AddressBarangay VARCHAR(100),
‎    AddressMunicipality VARCHAR(100),
‎    AddressProvince VARCHAR(100),
‎    AddressPostalCode VARCHAR(10),
‎    CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
‎);

‎CREATE TABLE ACADEMIC_RECORD (
‎    AcademicRecordID INT PRIMARY KEY AUTO_INCREMENT,
‎    StudentID INT,
‎    SubjectCode VARCHAR(20),
‎    SubjectName VARCHAR(100),
‎    PrelimGrade DECIMAL(4,2) CHECK (PrelimGrade >= 0 AND PrelimGrade <= 100),
‎    MidtermGrade DECIMAL(4,2) CHECK (MidtermGrade >= 0 AND MidtermGrade <= 100),
‎    FinalGrade DECIMAL(4,2) CHECK (FinalGrade >= 0 AND FinalGrade <= 100),
‎    Semester VARCHAR(10) CHECK (Semester IN ('1st', '2nd')),
‎    SchoolYear VARCHAR(20),
‎    TeacherName VARCHAR(100),
‎    FOREIGN KEY (StudentID) REFERENCES STUDENT(StudentID) ON DELETE CASCADE,
‎    FOREIGN KEY (SubjectCode) REFERENCES SUBJECT(SubjectCode)
‎);
