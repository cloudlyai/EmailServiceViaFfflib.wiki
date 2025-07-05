
# Implement Separation of Concern (SoC) design Principal using fflib Common Library: Salesforce- Practical Example 

## 1.	Use Case: 
•	Receive email with Csv attachment in Salesforce via Apex Email Service 
•	Parse the Csv and populate data in Salesforce objects (Standard + custom)

## 2.	What is Separation of Concern Design Principle?
It is a design principle that divides a program (application code) into distinct sections where each section addresses a separate concern or responsibility. Each module should have a single, well-defined purpose and minimal overlap with other modules.

## 3.	Key benefits:
 
•	Maintainability - Changes to one concern don't ripple through unrelated parts of the system.

•	Testability - Individual components can be tested in isolation without complex setup.

•	Reusability - Well-separated modules can be e	asily reused across different parts of the application.

•	Readability - Code is easier to understand when each module has a clear, single responsibility.

•	Parallel Development - Different team members can work on separate concerns simultaneously without conflicts.

•	Reduced Duplication - Centralizing related functionality prevents code repetition and ensures single source of truth

## 4.	Use Case Details: 

Receive details from external system in the form of csv attachment in the email and create records of following Intact objects using email service.
•	Account
•	Contact 
•	Firm Activity (Custom Object)

## 5.	Schema: 
![image](https://github.com/user-attachments/assets/ea19a83c-89ee-49d3-a7f1-0970cf31c162)

 
Figure 1(Schema)

## 6.	CSV File (sample that can be used)
See screenShot in the end.
 
## 7.	Project Structure: Mainly Consists of 
a.	Classes 
b.	Objects

c.	GitHub: [Link Of Project](https://github.com/cloudlyai/EmailServiceViaFfflib/tree/main/force-app/main/default/)


## 8.	Class Diagram 
![image](https://github.com/user-attachments/assets/33749a1c-fe78-4fd5-bdce-e9b44e10bc93)

  
Figure 2 (Class Diagaram)



## 9.	Class Structure: 

### I.	CSVEmailServiceHandler
What It Does: First up, CSVEmailServiceHandler is our email service entry point, automatically triggered by Salesforce to receive emails with CSV attachments. It validates the CSV file and dynamically instantiates the service class using reflection to process the data. 
Benefits: Uses reflection for loose coupling, enabling flexible service class selection without code changes. It is reusable and can be efficiently applied to other similar functionalities.

### II.	EmailServUtility
What It Does: EmailServUtility is a helper class that does file validations & provides the service class name, like Email_Service_impl, based on a configuration (e.g., business unit BFSA). It enables dynamic instantiation in the email handler. 
Benefits: Supports configurability and loose coupling via reflection, aligning with the Dependency Inversion Principle. Centralizes service class selection via metadata, simplifying maintenance and testing.

### III.	Email_Service_impl
What It Does: Email_Service_impl is the core service class that parses the CSV using , some mechanism, ensure creation of one Account and Case, and creates multiple Firm_Activity__c records. It coordinates with selectors, domain, and unit of work layers. 
Benefits: Follows Separation of Concerns by isolating CSV processing logic. Leverages fflib factories for dependency injection, enhancing testability and modularity.

### IV.	EmailServiceAppFactory
What It Does: EmailServiceAppFactory is our central registry, defining fflib factories to instantiate services, selectors, domains, and unit of work for Account, Case, and Firm_Activity__c processing. 
Benefits: Implements the Factory Pattern for dependency injection, promoting loose coupling. Centralizes configuration, making it easy to swap implementations for testing or new requirements.

### V.	Activity_Selector
What It Does: Activity_Selector queries Activity__c records to map ActivityCode from the CSV to their IDs, used for creating Firm_Activity__c records. 
Benefits: Adheres to the Selector Pattern, encapsulating query logic for reusability. Supports Separation of Concerns by isolating data access from business logic.

### VI.	AccountsDomain
What It Does: AccountsDomain handles domain logic for Account records, applying defaults and validation rules (e.g., for SourceSystemFirmID) before DML operations. 
Benefits: Follows the Domain Pattern for encapsulating business logic. Ensures consistency and reusability of Account-specific rules, aligning with Separation of Concerns.

### VII.	CasesDomain
What It Does: CasesDomain manages domain logic for Case records, validating fields to ensure data integrity before saving. 

Benefits: Implements the Domain Pattern, isolating Case business rules. Promotes maintainability and scalability by separating validation from service logic.

## A point to note before Actual demo: …..

This is just a Proof of Concept or a working example to show benefits of using fflib library.  Ofcourse a lot of coding best practices can still be applied on top of this.

## Final points : 
**After deployment: **

Don't forget to create record in custom metadata - with same area(As of now hardcoded) used in Apex CSVEmailServiceHandler class to instantiate your service layer class( Email_Service_impl)

Secondly,  create few sample Activity records with name field populated with some sameple values for e.g. Investment, CarInsurace in separate records
This will be used to create records in junction objects. If activity tab is not created. Create that first.

Thirdly create CSV file as shown below and video
![image](https://github.com/user-attachments/assets/11dad54e-2afd-4a0b-b32c-786170931800)

Lastly create Email service along with its address(Child) as shown in video ensure it can receive attachments(atleast text) by choosing right setting

