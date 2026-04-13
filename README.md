‎CREATE TABLE TEACHER (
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
