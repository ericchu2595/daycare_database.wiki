**Relational Model:**

Guardian (Guardian_ID (Key),  First_Name , Last_Name, Street_Address, City, State, Zip_Code,  Gender, SSN, Cell_Number, Home_Number, Enroll_Date)

Programs (Program_ID (Key), Program_Name, Program_Description, Age_Group, Program_Size, Days_Per_Week, Hours_Per_Day, Total_Days, Meal_Plan, Start_Date, End_Date)

Child (Child_ID (Key), First_Name, Last_Name, DOB, Gender, SSN, Age, Emergency_Contact, Food_Allergies, Meal_Preference, Napping_Hours, Start_Date, End_Date, Guardian_ID (Foreign Key), Program_ID (Foreign Key))

Supplies (Product_ID (Key), Product_Name, Date_Purchased, Supplier_Name, Cost, Quantity)
Program_Supplies (Program_ID (Foreign Key) (Key), Product_ID (Foreign Key) (Key))

Vendors (Vendor_ID (Key), Vendor_Name, Vendor_Description, Phone_Number, Street_Address, City, State, Zip_Code, Purchase_Date, Payment_Date)
Supplies_Vendors (Product_ID (Foreign Key) (Key), Vendor_ID (Foreign Key) (Key))

Employee (Employee_ID (Key), First_Name, Last_Name, Street_Address, City, State, Zip_Code, Gender, Pay_Rate, SSN, Start_Date, Job)
Employee_Vendors (Employee_ID (Foreign Key) (Key), Vendor_ID (Foreign Key) (Key))

Program_Employee (Program_ID (Foreign Key) (Key), Employee_ID (Foreign Key) (Key))	
