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


(realistic data)

-- Insert SUBJECTS
INSERT INTO SUBJECT (SubjectName, Units, Department, SubjectCode) VALUES
('Mathematics I', 3.0, 'Mathematics', 'MATH101'),
('English I', 3.0, 'English', 'ENG101'),
('Science I', 3.0, 'Science', 'SCI101'),
('Filipino I', 3.0, 'Filipino', 'FIL101'),
('PE I', 2.0, 'PE', 'PE101');

-- Insert TEACHERS
INSERT INTO TEACHER (ContactNumber, Department, Qualification, Sex, 
                    AddressBarangay, AddressMunicipality, AddressProvince, AddressPostalCode,
                    FirstName, MiddleName, LastName) VALUES
('09171234567', 'Mathematics', 'BSCS, MAEd', 'Male', 'Poblacion', 'Naga City', 'Camarines Sur', '4400', 'Juan', 'Dela', 'Cruz'),
('09172345678', 'English', 'AB English, PhD', 'Female', 'San Jose', 'Naga City', 'Camarines Sur', '4401', 'Maria', 'Santos', 'Reyes'),
('09173456789', 'Science', 'BS Biology', 'Male', 'Balatas', 'Naga City', 'Camarines Sur', '4402', 'Pedro', '', 'Gomez'),
('09174567890', 'Filipino', 'AB Filipino', 'Female', 'Cararayan', 'Naga City', 'Camarines Sur', '4403', 'Ana', 'Lim', 'Tan');

-- Insert ADMIN
INSERT INTO ADMIN (FirstName, MiddleName, LastName, Username, Password, ContactNumber, EmailAddress, Sex, Position, Department) VALUES
('Administrator', '', 'Admin', 'admin', SHA2('admin123', 256), '09175678901', 'admin@school.com', 'Male', 'School Administrator', 'Administration');

-- Insert STUDENT
INSERT INTO STUDENT (LRN, FullName, MotherName, FatherName, GuardianName, Age, Sex, Birthdate, 
                    PlaceOfBirthBarangay, PlaceOfBirthMunicipality, PlaceOfBirthProvince, PlaceOfBirthPostalCode,
                    Religion, AddressBarangay, AddressMunicipality, AddressProvince, AddressPostalCode,
                    EnrollmentStatus, SchoolYear) VALUES
('12345678901234', 'John Doe', 'Mary Doe', 'Peter Doe', NULL, 16, 'Male', '2008-05-15',
 'Poblacion', 'Naga City', 'Camarines Sur', '4400', 'Catholic', 'Poblacion', 'Naga City', 'Camarines Sur', '4400', 'Enrolled', '2024-2025'),
('98765432109876', 'Jane Smith', 'Rose Smith', 'Michael Smith', NULL, 15, 'Female', '2009-03-22',
 'San Jose', 'Naga City', 'Camarines Sur', '4401', 'Protestant', 'San Jose', 'Naga City', 'Camarines Sur', '4401', 'Enrolled', '2024-2025'),
('55566677788899', 'Pedro Reyes', 'Carmen Reyes', 'Jose Reyes', NULL, 16, 'Male', '2008-07-10',
 'Balatas', 'Naga City', 'Camarines Sur', '4402', 'Catholic', 'Balatas', 'Naga City', 'Camarines Sur', '4402', 'Enrolled', '2024-2025');

-- Insert ACADEMIC_RECORDS (Student enrollments)
INSERT INTO ACADEMIC_RECORD (StudentID, SubjectID, TeacherID, Semester, SchoolYear) VALUES
(1, 1, 1, '1st', '2024-2025'),  -- John Doe - Math - Teacher Cruz
(1, 2, 2, '1st', '2024-2025'),  -- John Doe - English - Teacher Reyes
(2, 1, 1, '1st', '2024-2025'),  -- Jane Smith - Math - Teacher Cruz
(2, 3, 3, '1st', '2024-2025'),  -- Jane Smith - Science - Teacher Gomez
(3, 4, 4, '1st', '2024-2025');  -- Pedro Reyes - Filipino - Teacher Tan

-- Insert GRADES
INSERT INTO GRADES (AcademicRecordID, PrelimGrade, MidtermGrade, FinalGrade) VALUES
(1, 85.50, 88.00, 90.25),
(2, 92.00, 95.50, 94.75),
(3, 78.25, 82.00, 80.50),
(4, 88.75, 91.25, 89.00),
(5, 75.00, 76.50, 77.25);

