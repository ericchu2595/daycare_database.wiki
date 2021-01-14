# **Welcome to the Daycare Database Wiki!**

**I.    Business Scenario**
 
Our daycare company has been operating in Brooklyn, New York for the past 10 years. Over the course of our business, we have realized that each child needs his/her proper attention, and that there are a lot of people, steps, and various moving parts in the process. Customers can sign up for certain programs, and plans, and it is our job to keep everything in order. We have been collecting information about our clients and children in an outdated way, in which we were heavily Excel and spreadsheet based. Now, as we continue to grow, we are looking for a new and more technological way to keep all of our information in an easy to navigate, and organized database. We are seeking to replace our previous manual method of tracking the business with a more efficient and scalable database where we can more easily store, manage, update, and retrieve our data. Through organizing our data in a more effective and automated way, we will be able to provide our customers with better service, and continue to grow our business as a whole. 

The information needed in order to take advantage of this opportunity, and create an efficient database includes customer information like name, cell phone number, address, etc. We will also need to know what the parents (customers) are looking for in terms of taking care of their child, such as what program/services they would like their child to be in, which meal plan they would need, toys they would want, how long the child would be at the daycare, medical needs and other specifications. It's also important to keep track of the different vendors the daycare would need supplies from, such vendors for food, toys and managing finances. In addition, we need to monitor the Employee of the daycare, such as their hourly wages/salaries, home address and contact information among other things.

Initial list of entities (tables) that have been identified. This should come naturally from the above discussions.

Some entities may include, but are not limited to:
Guardian
Child
Program
Employee
Supplies
Vendors 

**II. ER Model using UML Notation**

![image](https://user-images.githubusercontent.com/65094289/104543560-ac3c9f00-55f3-11eb-8ca1-d12f7958151d.png)

Relationship Sentences:

One Guardian MAY BE (0) enrolling one or more (*) Children 0..*
One Child MUST BE (1) enrolled by one and only one (1) Guardian 1..1

One Child MUST BE (1) placed into one and only one (1) Program 1..1
One Program MAY BE (0) containing one or more (*) Children 0..*

One Program MUST BE (1) including one or more (*) Supplies 1..*
One Supply MAY BE (0) used in one or more (*) Programs 0..*

One Program MUST BE (1) employing one or more (*) Employee 1..*
One Employee MAY BE (0) working in one or more (*) Program 1..*

One Supply MAY BE (0) provided by one or more (*) Vendors 0..*
One Vendor MUST BE (1) providing one or more (*) Supplies 1..*

One Employee MUST BE (1) ordering from one or more (*) Vendors 1..*
One Vendor MAY BE (0) fulfilling an order from one or more (*) Employee 0..*


**III. Conversion to Relational Model**

Relational Model:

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


