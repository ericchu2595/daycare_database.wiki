# ## **Normalization (Steps):**

Child (Child_ID, First_Name, Last_Name, DOB, Gender, SSN, Age, Emergency_Contact, Food_Allergies, Meal_Preference, Napping_Hours, Start_Date, End_Date, GuardianID, Program_ID)
Key: Child_ID
FD1: Child_ID → First_Name, Last_Name, DOB, Gender, SSN, Age, Emergency_Contact, Food_Allergies, Meal_Preference, Napping_Hours, Start_Date, End_Date, Guardian_ID, Program_ID

Guardian (Guardian_ID,  First_Name, Last_Name, Street_Address, City, State, Zip_Code,  Gender, SSN, Cell_Number, Home_Number, Enroll_Date)
Key: Guardian_ID
FD1: Guardian_ID →  First_Name , Last_Name, Street_Address, City, State, Zip_Code,  Gender, SSN, Cell_Number, Home_Number, Enroll_Date

Supplies (Product_ID, Product_Name, Date_Purchased, Supplier_Name, Cost, Quantity)
Key: Product_ID
FD1: Product_ID → Product_Name, Date_Purchased, Supplier_Name, Cost, Quantity

Programs (Program_ID, Program_Name, Program_Description, Age_Group, Program_Size,  Days_Per_Week, Hours_Per_Day, Total_Days, Meal_Plan, Start_Date, End_Date)
Key: Program_ID
FD1: Program_ID → Program_Name, Program_Description, Age_Group, Program_Size,  Days_Per_Week, Hours_Per_Day, Total_Days, Meal_Plan, Start_Date, End_Date

Vendors (Vendor_ID, Vendor_Name, Vendor_Description, Phone_Number, Street_Address, City, State, Zip_Code, Purchase_Date, Payment_Date)
Key: Vendor_ID
FD1: Vendor_ID → Vendor_Name, Vendor_Description, Phone_Number, Street_Address, City, State, Zip_Code, Purchase_Date, Payment_Date

Employee (Employee_ID, First_Name, Last_Name, Street_Address, City, State, Zip_Code,  Gender, Pay_Rate, SSN, Start_Date, Job)
Key: Employee_ID 
FD1: Employee_ID → First_Name, Last_Name, Street_Address, City, State, Zip_Code, Gender, Pay_Rate, SSN, Start_Date, Job

**Final Set of Relations:**

Child (Child_ID, First_Name, Last_Name, DOB, Gender, SSN, Age, Emergency_Contact, Food_Allergies, Meal_Preference, Napping_Hours, Start_Date, End_Date, Guardian_ID, Program_ID)
Key: Child_ID
FD1: Child_ID → First_Name, Last_Name, DOB, Gender, SSN, Age, Emergency_Contact, Food_Allergies, Meal_Preference, Napping_Hours, Start_Date, End_Date, Guardian_ID, Program_ID

1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies


Guardian (Guardian_ID,  First_Name , Last_Name, Street_Address, City, State, Zip_Code,  Gender, SSN, Cell_Number, Home_Number, Enroll_Date)
Key: Guardian_ID
FD1: Guardian_ID →  First_Name , Last_Name, Street_Address, City, State, Zip_Code,  Gender, SSN, Cell_Number, Home_Number, Enroll_Date

1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies

Supplies (Product_ID, Product_Name, Date_Purchased, Supplier_Name, Quantity, Cost) 	
Key: Product_ID
FD1: Product_ID → Product_Name, Date_Purchased, Supplier_Name, Quantity, Cost

1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies

Programs (Program_ID, Program_Name, Program_Description, Age_Group, Program_Size,  Days_Per_Week, Hours_Per_Day, Total_Days, Meal_Plan, Start_Date, End_Date)
Key: Program_ID
FD1: Program_ID → Program_Name, Program_Description, Age_Group, Program_Size,  Days_Per_Week, Hours_Per_Day, Total_Days, Meal_Plan, Start_Date, End_Date

1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies

Vendors (Vendor_ID, Vendor_Name, Vendor_Description, Phone_Number, Street_Address, City, State, Zip_Code)
Key: Vendor_ID
FD1: Vendor_ID  → Vendor_Name, Vendor_Description, Phone_Number, Street_Address, City, State, Zip_Code

1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies

Employee(Employee_ID, First_Name, Last_Name, Street_Address, City, State, Zip_Code,  Gender, Pay_Rate, SSN, Start_Date, Job)
Key: Employee_ID 
FD1: Employee_ID → First_Name, Last_Name, Street_Address, City, State, Zip_Code, Gender, Pay_Rate, SSN, Start_Date, Job

1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies

Program_Supplies(Program_ID), Product_ID)

1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies

Supplies_Vendors (Product_ID, Vendor_ID)

1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies

Employee_Vendors (Employee_ID, Vendor_ID)

1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies

Program_Employee (Program_ID, Employee_ID)	
1NF: Meets the definition of a relation
2NF: No partial Key dependencies
3NF: No transitive dependencies

**As you can see, all of our final set of relations are in 3NF. We first checked to see if our relations were in first normal form, which they are since all of our relations meet the definition of a relation. Second, we found that our relations were in second normal form since there were no partial key dependencies found in any of our relations. Finally, all of our relations were also in third normal form, since no transitive dependencies were found either. It is important to note that we originally had a functional dependency for our Guardian, Employee and Vendors relations of “Zip Code→City, State.” However, for the purposes of this small project, we denormalized City and State back to their original relations.**