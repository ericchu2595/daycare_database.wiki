**II. ER Model using UML Notation**

![image](https://user-images.githubusercontent.com/65094289/104543560-ac3c9f00-55f3-11eb-8ca1-d12f7958151d.png)

**Relationship Sentences:** 

One Guardian MAY BE (0) enrolling one or more ( * ) Children 0..*

One Child MUST BE (1) enrolled by one and only one (1) Guardian 1..1

One Child MUST BE (1) placed into one and only one (1) Program 1..1

One Program MAY BE (0) containing one or more ( * ) Children 0..*

One Program MUST BE (1) including one or more ( * ) Supplies 1..*

One Supply MAY BE (0) used in one or more ( * ) Programs 0..*

One Program MUST BE (1) employing one or more ( * ) Employee 1..*

One Employee MAY BE (0) working in one or more ( * ) Program 1..*

One Supply MAY BE (0) provided by one or more ( * ) Vendors 0..*

One Vendor MUST BE (1) providing one or more ( * ) Supplies 1..*

One Employee MUST BE (1) ordering from one or more ( * ) Vendors 1..*

One Vendor MAY BE (0) fulfilling an order from one or more ( * ) Employee 0..*

