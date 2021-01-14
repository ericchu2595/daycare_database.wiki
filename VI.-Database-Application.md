### Navigation Form

![image](https://user-images.githubusercontent.com/65094289/104551111-3c82e000-5604-11eb-9b81-02af39e6e4a7.png)

The Navigation Form provided here links together our forms and reports in a user-friendly manner. The user can choose which form or report he/she wants to access by clicking on the tabs across the top of the form. This Navigation form can be selected from the list of the forms on the left tab along Access.

### Forms

![image](https://user-images.githubusercontent.com/65094289/104551153-53293700-5604-11eb-8abf-beb7b3090789.png)

The Child Data Entry Form is used to add a new child to the daycare database with a new Child ID and input their related information like date of birth, allergies, etc. The Child can also be selected from the Child_ID combo box. The user will be able to save their changes by clicking the ‘save’ button, they will be able to fill out a new vendor form by clicking the ‘new’ button and once they’re done with this form they can close it by clicking the ‘close’ button.

![image](https://user-images.githubusercontent.com/65094289/104551214-7653e680-5604-11eb-8c66-32e816b7dabd.png)

The Employee Data Entry Form is used to look up Employees, update information, and add a new Employee. The user can input other Employee information like their home address, hourly pay rate, start date, job title, and other personal information. The user will be able to save their changes by clicking the ‘save’ button, they will be able to fill out a new vendor form by clicking the ‘new’ button and once they’re done with this form they can close it by clicking the ‘close’ button.

![image](https://user-images.githubusercontent.com/65094289/104551240-866bc600-5604-11eb-955e-93bffba80494.png)

![image](https://user-images.githubusercontent.com/65094289/104551270-91265b00-5604-11eb-9854-e6056d7a629c.png)

The purpose of the Guardian Data Entry Form is to enter different Guardian information including a new Guardian ID, first and last name, living information, and personal information. In addition, you can also view existing guardians, and the child/children associated with them. This is provided through the creation of the Child_Guardian Subform. The Guardian_ID and the Child_ID can be selected from their respective combo boxes. The user will be able to save their changes by clicking the ‘save’ button, they will be able to fill out a new vendor form by clicking the ‘new’ button and once they’re done with this form they can close it by clicking the ‘close’ button.

![image](https://user-images.githubusercontent.com/65094289/104551294-a26f6780-5604-11eb-94d7-636946c4eb1d.png)

![image](https://user-images.githubusercontent.com/65094289/104551320-ae5b2980-5604-11eb-925c-2deb5876fc44.png)

The Programs Form is used to query and update attributes of the programs. The user can insert all of the necessary information for each given program including its name, description, and other information about the program. This form can also be used to view the children enrolled in a specific program. This is provided through the creation of the Child_Program Subform. The Program_ID and the Child_ID can be selected from their respective combo boxes. The user will be able to save their changes by clicking the ‘save’ button, they will be able to fill out a new vendor form by clicking the ‘new’ button and once they’re done with this form they can close it by clicking the ‘close’ button.

![image](https://user-images.githubusercontent.com/65094289/104551353-ba46eb80-5604-11eb-90eb-7ce43dd537e6.png)

The Supplies Data Entry Form records the supplies ordered including date purchased, quantity, and costs. The Daycare can elect to choose which Vendor to order from, along with how many of their products they’d like to purchase for use at the Daycare. The Product_ID can be selected from the combo box. The user will be able to save their changes by clicking the ‘save’ button, they will be able to fill out a new vendor form by clicking the ‘new’ button and once they’re done with this form they can close it by clicking the ‘close’ button.

![image](https://user-images.githubusercontent.com/65094289/104551387-ccc12500-5604-11eb-8632-7d5887b09c9e.png)

The Vendors Forms lists and updates information related to the vendors. The user can enter the Vendor Name, Vendor Description, Phone Number, Street Address, City, State and Zip Code in their appropriate fields. The user will also be able to pick the appropriate Vendor_ID from the drop down option. The user will be able to save their changes by clicking the ‘save’ button, they will be able to fill out a new vendor form by clicking the ‘new’ button and once they’re done with this form they can close it by clicking the ‘close’ button.

### Reports

![image](https://user-images.githubusercontent.com/65094289/104551494-faa66980-5604-11eb-84ab-e5b4306e1aa5.png)

The Child Guardian report shows all registered children’s guardian’s contact information.

Based on query:

`SELECT c.Child_ID, c.First_Name AS Child_First_Name, c.Last_Name AS Child_Last_Name, c.Age, c.Gender, g.Guardian_ID, g.First_Name AS Guardian_First_Name, g.Last_Name AS Guardian_Last_Name, g.Cell_Number, g.Street_Address`

`FROM Child AS c LEFT JOIN Guardian AS g ON c.Guardian_ID = g.Guardian_ID`

`ORDER BY c.First_Name;`

![image](https://user-images.githubusercontent.com/65094289/104551602-2cb7cb80-5605-11eb-8f01-7eaec5cf6327.png)

This report lists each of the children’s SSN, allergies, emergency contact and the program that they are in.

Based on query: 

`SELECT Child.First_Name, Child.Last_Name, Child.SSN, Child.Emergency_Contact, Child.Food_Allergies, Child.Program_ID AS Child_Program_ID`

`FROM Child;`

![image](https://user-images.githubusercontent.com/65094289/104551659-4e18b780-5605-11eb-92cd-4500832232ea.png)

This report provides the total salary of each employee for the entire length of the year. The report lists each employee’s name, total hours worked, pay rate, and their total salary. Assuming each employee works their total hours of 860 for the year, receiving their hourly pay rate, their total salary will be the result in the rightmost column. 

Based on query: 

`SELECT DISTINCT e.First_Name, e.Last_Name, (p.Hours_Per_Day * p.Total_Days) AS Total_Hours, e.pay_rate AS Pay_Rate, (Total_Hours * e.Pay_Rate) AS Total_Salary`

`FROM Employee AS e, Programs AS p;`

![image](https://user-images.githubusercontent.com/65094289/104551697-61c41e00-5605-11eb-9a58-cdd22083b255.png)

This report shows the total costs of the supplies purchased. This was calculated through multiplying the quantity of each supply order times the cost of each item of supplies. 

Based on query:

`SELECT Product_Name, (Quantity*Cost) AS Total_Cost`

`FROM Supplies`

`ORDER BY Product_Name;`

![image](https://user-images.githubusercontent.com/65094289/104551741-71436700-5605-11eb-86c3-980fa3a3894f.png)

This report shows all of the children in P102.

Based on query:

`SELECT Child_ID, First_Name, Last_Name, Program_ID`

`FROM Child`

`WHERE Program_ID = 'P102';`













