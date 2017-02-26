##APEX CODING CONVENTIONS

This document is intended to provide a guideline for writing well formed APEX code.  This is intended to be a living document that will be updated when necessary to update the standard.  The most important mindset to have when approaching this document is the code we are writing isn't my code, or your code.  It's our code and we want it to be as consumable, maintainable, and extensible as possible while providing a base structure that makes some decisions about how the code is written easy to consume and verify.

###Documentation
The main thing to remember when writing comments is they are for any developer that has to touch the code at a later date be it you coming back update the file or some other developer.  By following a standard syntax the code is always easily consumed and understood.

- All class and methods should be commented following the [Javadoc](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html#sourcefiles) syntax. There should be 1 space between the * and the comment content.

```
/**
 * @author: CREATOR_NAME (ORGANIZATION_NAME)
 * @version: 1.0 (MM/DD/YYYY)
 * @original-requirement:
 * The first sentence should be a high level overview of the function provided by the class or method.
 * It should contain complete sentences, and have line breaks so that the no line goes beyond 120 characters.
 * It should use the /** syntax with a * on every line, ending with a **/ formatted like this comment.
 *  
 * @version: 2.0 (MM/DD/YYYY)
 * Any changes described at a high level
 *
 * Rev 3 (MM/DD/YYYY)
 * Any changes described at a high level
 *
 * @unit-test: {name of the Class with UnitTest(s) that cover this class}
 * 
 * Object(s) Referenced: Account, Contact
 **/
```
 - Parameters and return values should be documented using the @param and @returns keywords.
 
```
/**
 * Note there should be a blank line between the description and the @param(s) and @return values.
 * 
 * @param String inputValue - The value of the input.  
 * @param List<Contact> - A list of contact to be updated.
 * @return List<Contact> - The updated list of Contacts.
 **/
```
 - Getters and Setters are excluded from requiring comments unless there is special handling in either 
 method.
 - All methods should have  blank line following the curly bracket ending the method.
 - All lines in the code should have proper/clean indentation
 - If there is a piece of code that is complex or confusing then add a comment to detail the functionality.
 
```
/**
 * @author: Mohan Kumar (Feuji Inc)
 * @version: 1.0 (MM/DD/YYYY)
 * @original-requirement:
 * The LeadProcess class is used to process Leads in a Batchable fashion.
 *  
 * @version: 2.0 (MM/DD/YYYY)
 * Any changes described at a high level
 *
 * Rev 3 (MM/DD/YYYY)
 * Any changes described at a high level
 *
 * @unit-test: {name of the Class with UnitTest(s) that cover this class}
 * 
 * Object(s) Referenced: Account, Contact
 **/
global class LeadProcessor implements Database.Batchable<sObject> {

    // Comments are optional here depending on if the variable is obvious (like username) and 
    // has no logic in the getter/setter.
    public String username { get; set; }
    
    /**
     * Method used to prepare the data required for the batch update.
     * 
     * @param Database.BatchableContext bc - Batchable context injected into the batchable handler.
     * @returns Database.QueryLocator - The query locator instance that is configured ot select all
     *   Leads.
     **/ 
    global Database.QueryLocator start(Database.BatchableContext bc) {
		return Database.getQueryLocator(
        'SELECT Id, LeadSource FROM Lead'
        );
    }

    /**
     * Method used to execute the batch update.
     * 
     * @param Databse.BatchableContext bc - The BatchableContext.
     * @param List<Lead> leads - The leads to be updated.
     **/
    global void execute(Database.BatchableContext bc, List<Lead> leads){
        for(Lead l : leads) {
            // Update the LeadSource field for every Lead to the value Dreamforce.
            l.LeadSource = 'Dreamforce';
        }
        UPDATE leads;
    }    

    /**
     * Method executed on completion of the batch update. 
     * Usused.
     * 
     * @param Database.BatchableContext bc - The BatchableContext.
     **/
    global void finish(Database.BatchableContext bc){
        // nothing to process.
    }    

}
``` 

###Documentation Anti-patterns
- Avoid simply repeating the method name in your comments.  The comment is intended to inform the reader about the function of the code.

```
// Badness
/**
 * Add a Phone number.
 * 
 * @param Phone phone - The phone number.
 **/
 public void addAPhoneNumber(Phone phone) {
 ...
```
- Do not comment out code in the codebase(Dead Code).  The code repository manages additions and deletes for us should we need to revisit code that was deleted previously. 

###Unit Testing
Unit tests serve several purposes.  
- We should write tests that fully exercise the logic in the method under test.  
- The test should also provide clear documentation of what the development was considering when writing the logic.
- Be sure to not only focus on code coverage, but to also consider testing input and output from the method.  
- Tests should cover both the success and failure conditions of execution & test methods must have asserts in them.
- Use utility methods to update the data required by the test.  
- Be sure to follow the [DRY](https://en.wikipedia.org/wiki/Don't_repeat_yourself) rule if you write a utility that could be reused in other tests.  Don't just copy and paste.
- Test classes should be named according to the class they are testing.  `Test` should be appended to the Class name under test so that the files are grouped together. LeadProcessor.cls -> LeadProcessorTest.cls
- If a bug is found in the code and you fix it, be sure to add a text to verify that the bug has been fixed.

If you are finding it hard to write tests for the method you should go back and revisit the logic and determine is there is an opportunity to refactor the method to make it easier to test. 
- [https://developer.salesforce.com/page/An_Introduction_to_Apex_Code_Test_Methods](https://developer.salesforce.com/page/An_Introduction_to_Apex_Code_Test_Methods)
- [https://developer.salesforce.com/page/How_to_Write_Good_d_Unit_Tests](https://developer.salesforce.com/page/How_to_Write_Good_d_Unit_Tests)

### Coding Syntax
- Always include curly braces on if/else if/else statements.

```
if (thing == true) doThing(); // no
if (thing == true) { // yes
  doThing();
}
```
- Even though APEX is case insensitive also following the stand Java Patterns around declaring values and using camelCase.

```
string MyString = 'abcdefg'; // no
String myString = 'abcdefg'; // yes
```
- CamelCase over snake_case in all instances but constants.
- Constants should be snake case and all CAPs
- Constants should used in every case where you are hard coding a value.  Choose which class to insert the constant based on the usage potential.  If it's only for the current class include it there.  If it's specific to a certain kind of functionality then create a class for it (AccountConstants.cls), or is it is globally reusable then put it in the Constants class.

```
  public final static String I_AM_A_CONSTANT = 'The constant String';
```
- If a constant is only specific the class where it's being used then it should be declared as private static just below the class definiation (User the 

### APEX Specific Best Practices
 - [https://developer.salesforce.com/page/Apex_Code_Best_Practices](https://developer.salesforce.com/page/Apex_Code_Best_Practices)
 - [https://developer.salesforce.com/blogs/developer-relations/2015/01/apex-best-practices-15-apex-commandments.html](https://developer.salesforce.com/blogs/developer-relations/2015/01/apex-best-practices-15-apex-commandments.html)
 - [http://blog.jeffdouglas.com/2010/10/21/force-com-programming-best-practices/](http://blog.jeffdouglas.com/2010/10/21/force-com-programming-best-practices/)
