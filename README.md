# SDA Lab 06 – Cohesion & Refactoring
**Student Name:** Samia Arshad  
**Roll Number:** 2025-SE-15  
**Course:** Software Design & Architecture  
**Program:** BSc Software Engineering  
**Semester:** 3rd Semester

## Task 1: Cohesion Diagnosis & Department Grouping# SDA-Lab06-Cohesion-Refactoring
**Refactoring a ‘God Class’ into High-Cohesion Module**
**Step 1.1:** Identify the Current Cohesion Level
Answer: The current cohesion level of HostelSuperSystem is “Coincidental Cohesion” because it contains different and unrelated operations in one single class.
**Step 1.2:** Justify Your Diagnosis
Answer: The HostelSuperSystem has Coincidental Cohesion because it contains different and unrelated responsibilities in one class. Room allocation, food preparation, electricity billing, Wi-Fi repair, and salary calculation have no direct connection with each other. Making changes in one function may affect other parts of the system and make maintenance difficult. Dividing this class into smaller modules will make the software easier to understand, update, and maintain.
**Step 1.3:** Create High-Cohesion Groups
The HostelSuperSystem is divided into four separate classes. Each class contains related attributes and operations according to its responsibility.

**Table 1: Class Grouping**
**No.	New Class Name	           Attributes (Data Stored)	                                    Operations (Tasks Performed)**
1	RoomAllocation	             studentName, studentRollNo, roomNumber	                      assignRoomToStudent()
2	MessManagement	             breakfastMenu, vegetableStockKg	                            cookDailyBreakfast(), orderVegetablesFromMarket()
3	FinanceAndBilling	           electricityUnitsUsed, feeAmountPaid, wardenMonthlyPay	      generateElectricityBill(), calculateWardenSalary(), printStudentFeeReceipt()
4	FacilityMaintenance	         wifiRouterStatus	                                            issueGymMembershipCard(), repairBrokenWiFiRouter()
**Table 2: Cohesion Types**
**No. Class Name	           Cohesion                      Type	Reason**
1  RoomAllocation	         Functional Cohesion	         All operations are related to student room allocation.
2  MessManagement	         Informational Cohesion	       It manages food-related data and operations.
3	 FinanceAndBilling	     Informational Cohesion	       It manages financial data and related operations.
4	 FacilityMaintenance	   Informational Cohesion	       It manages hostel facilities and maintenance-related operations.

**Embedded Previews of UML Diagrams**
![before](Task%202%20Class%20Diagram%20before%20Refactoring.drawio.png)

![after](Task%202%20Class%20Diagram%20after%20Refactoring.drawio.png)




