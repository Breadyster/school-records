-- STUDENT TABLE (Entity 1) 
CREATE TABLE STUDENT (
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

-- ACADEMIC_RECORD TABLE (Entity 2) - 
CREATE TABLE ACADEMIC_RECORD (
    AcademicRecordID INT PRIMARY KEY AUTO_INCREMENT,
    StudentID INT NOT NULL,
    SubjectID INT NOT NULL,
    TeacherID INT NOT NULL,
    Semester VARCHAR(10) CHECK (Semester IN ('1st', '2nd')),
    SchoolYear VARCHAR(20) NOT NULL,
    FOREIGN KEY (StudentID) REFERENCES STUDENT(StudentID) ON DELETE CASCADE,
    FOREIGN KEY (SubjectID) REFERENCES SUBJECT(SubjectID) ON DELETE CASCADE,
    FOREIGN KEY (TeacherID) REFERENCES TEACHER(TeacherID) ON DELETE SET NULL
);


-- TEACHER TABLE (Entity 3) 
CREATE TABLE TEACHER (
    TeacherID INT PRIMARY KEY AUTO_INCREMENT,
    ContactNumber VARCHAR(15),
    Department VARCHAR(50),
    Qualification VARCHAR(200),
    Sex ENUM('Male', 'Female', 'Other'),
    AddressBarangay VARCHAR(100),
    AddressMunicipality VARCHAR(100),
    AddressProvince VARCHAR(100),
    AddressPostalCode VARCHAR(10),
    FirstName VARCHAR(50) NOT NULL,
    MiddleName VARCHAR(50),
    LastName VARCHAR(50) NOT NULL
);

-- SUBJECT TABLE (Entity 4) 
CREATE TABLE SUBJECT (
    SubjectID INT PRIMARY KEY AUTO_INCREMENT,
    SubjectName VARCHAR(100) NOT NULL,
    Units DECIMAL(3,1) CHECK (Units > 0),
    Department VARCHAR(50),
    SubjectCode VARCHAR(20) UNIQUE NOT NULL
);

-- ADMIN TABLE (Entity 5) - Fixed: Removed invalid FKs, Added auth fields
CREATE TABLE ADMIN (
    AdminID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(50) NOT NULL,
    MiddleName VARCHAR(50),
    LastName VARCHAR(50) NOT NULL,
    Username VARCHAR(50) UNIQUE NOT NULL,
    Password VARCHAR(255) NOT NULL,
    ContactNumber VARCHAR(15),
    EmailAddress VARCHAR(100) UNIQUE,
    Sex ENUM('Male', 'Female', 'Other'),
    Position VARCHAR(100),
    Department VARCHAR(50),
    AddressBarangay VARCHAR(100),
    AddressMunicipality VARCHAR(100),
    AddressProvince VARCHAR(100),
    AddressPostalCode VARCHAR(10),
    CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- GRADES TABLE (Entity 6) 
CREATE TABLE GRADES (
    GradeID INT PRIMARY KEY AUTO_INCREMENT,
    AcademicRecordID INT NOT NULL,
    PrelimGrade DECIMAL(4,2) CHECK (PrelimGrade >= 0 AND PrelimGrade <= 100),
    MidtermGrade DECIMAL(4,2) CHECK (MidtermGrade >= 0 AND MidtermGrade <= 100),
    FinalGrade DECIMAL(4,2) CHECK (FinalGrade >= 0 AND FinalGrade <= 100),
    Remarks ENUM('Passed', 'Failed', 'Incomplete') GENERATED ALWAYS AS (
        CASE 
            WHEN FinalGrade >= 75 THEN 'Passed'
            WHEN FinalGrade < 75 AND FinalGrade > 0 THEN 'Failed'
            ELSE 'Incomplete'
        END
    ) STORED,
    FOREIGN KEY (AcademicRecordID) REFERENCES ACADEMIC_RECORD(AcademicRecordID) ON DELETE CASCADE
);
