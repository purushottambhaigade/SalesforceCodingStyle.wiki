# Contents of the Wiki

- [The Mission](Home)
- Style Guide
    - General Guidelines
    - Salesforce-specific Guidelines
        - Formatting
        - Naming
            + Triggers
            + Variables
            + Classes and Contents
        - Error Handling
        - Queries
        - Batches
        - Triggers
        - Testing
            + Functional Testing
            + Unit Tests
- [[Code Review Process|Code Review Process]]
- [[Version Control Process|Version Control Process]]

* * *

# General Guidelines

- While debug messages may be useful during development, do not leave debugs in code that will be deployed. A good way to make ensure that debugs aren’t moved upstream is to make sure that no debug messages are committed in the first place.
- Always __check your diffs__ before committing. This is to ensure that the contents of your commit are all intended and make sense.
- Never trust input. Make sure to perform necessary checks on input strings if they are going to be used programmatically (e.g. splits, numbers as strings, etc.)

# Salesforce-specific Guidelines

## Formatting

- Two spaces indicate a tab. Enable whitespace characters in your editor to be able to see what is being used in your files. Avoid mixing spaces and tab characters within a file, and definitely do not allow tabs and spaces to be mixed in a line.
- Prioritize the style of any files being edited, but when creating new files, prefer to use parallel braces.
- No spaces between function names and parentheses.
- One space between the top-most level of parentheses for any expression, optional within or as needed.
- One-line conditionals should still be wrapped in braces.
```
     // try to do this
     public static void function( List<String> argument1, Integer argument2 )
     {
          if( String.isBlank(someExpression.Field__c) )
          {
              continue;
          }

          // do some stuff
          ...
          try
          {
              update items;
          }
          catch( System.DmlException ex )
          {
              // handle errors
              ...
          }
     }
```

## Naming

- Avoid using snake_casing for naming anything in code. It unnecessarily lengthens names and is not native to either Java or Javascript.
- However, most config uses snake_casing, so remain consistent and follow conventions when needing to name fields, objects, labels, and other config items. Try to remain to code conventions when naming Static Resources, Labels, Pages, and other config items that do interact heavily with code.

#### *Triggers*

- All functionality relating to an object should be placed into a trigger with the name resembling that of the object. The name should be camel-cased and capitalized, removing any underscores and hyphens from the name of the object.

```
    Custom_Forecasting_Object__c --> CustomForecastingObject.trigger
    Lead --> Lead.trigger
```

#### *Variables*

- Avoid using single letter variables.
- Variables should be as relevant and descriptive as possible, while striving to not be too long.
- Map names are inherently difficult to generate, since their descriptions tend to be verbose. Try to describe what key is returned based on the input instead. Particularly for nested maps, make use of more context-relevant local variables to better indicate what the variables are used for.

```
    // bad
    Map<String, Map<String, List<Opportunity>> o = new Map<String, Map<String, List<Opportunity>>();

    // a little overboard
    Map<String, Map<String, List<Opportunity>> opportunitiesByTypeThenBySecondType = ...

    // happy medium
    Map<String, Map<String, List<Opportunity>> opportunitiesByTypeFor = ...
    ...
    Map<String, List<Opportunity>> opportunitiesByField = opportunitiesByTypeFor.get('somekeyvalue');
```
- Values that don't change should be CAPITALIZED and when possible, `static` and `final` to better indicate their nature.
    + It is worth noting that while `final` primitives cannot be modified and will throw an error when something tries to do so, `final` Data Structures and objects actually can still be modified, since their initial memory addresses are still the same after modification. For example, a `List` maintains the same memory location not matter how many elements are added to it. In that situation, the modifiers serve to act as indicators of intent more than anything else, but do continue to use them.
- Other variables should begin with a lower-cased letter and camel-cased.

#### *Classes and Contents*

- Classes should begin with a capital letter and be camel-cased.
- Methods should begin with a lower-cased letter and be camel-cased.
- Test classes should prefer to have `Test` appended, but prioritize maintaining how the instance already does it (e.g. if most of the Test classes have `Test` prefixed, continue to follow the convention).
- Batches should have `Batch` prefixed to indicate their nature.
- Controllers should have `Controller` appended to indicate their nature.
- Future methods should have `future` prefixed to indicate their nature.
- Make helper methods `private` whenever possible to reduce possible external dependencies.

## Error Handling

- There are very few cases in which Exceptions can be unhandled (e.g. within future methods, system calls [generally]). Make sure to handle all `DmlException`s as the situation dictates, either with a `catch` (trigger context), `addMessages` (controller context), or by checking `SaveResult`s (batch context).

__Trigger__

```
    trigger CustomObjectTrigger on Custom_Object__c (before update, after update) {

        CustomObjectService.descriptiveMethodName( trigger.New, trigger.oldMap );
    }

    public class CustomObjectService {

        public static void descriptiveMethodName( List<Custom_Object__c> incomingObjects,
                                                  Map<Id, Custom_Object__c> oldObjectsMap ) {
            
            List<Other_Object__c> otherObjectsToUpdate = new List<Other_Object__c>();
            // do some business logic
            ...

            try {
                update otherObjectsToUpdate;
            } catch( System.DmlException ex ) {
                for( Integer errorIndex = 0; errorIndex < ex.getNumDml(); errorIndex++ ) {
                    Other_Object__c errorObject = otherObjectsToUpdate[ex.getDmlIndex(errorIndex)];
                    oldObjectsMap.get(errorObject.Object_Lookup__c).addError( ex.getDmlMessage(errorIndex) );
                }
            }
        }
    }
```

__Page__

```
    public class MassEditCustomObjectController {

        public MassEditCustomObjectController( ApexPages.StandardController standardCont ) {

            if( String.isBlank( standardCont.getId() ) ) {
                ApexPages.addMessage( new ApexPages.Message( ApexPages.Severity.WARNING,
                                      System.Labels.MassEditCustomObject_NeedsParent );
                return;
            }
        }
    }

    <apex:page standardController="Parent_Object__c">
        <apex:form>
            <apex:pageMessages/>
        </apex:form>
    </apex:page>
```

__Batch__

```
    public class BatchCustomObjectTrueUp implements Database.Batchable<SObject>, Database.Stateful, Schedulable {

        public List<String> errors;

        public BatchCustomObjectTrueUp() {

            this.errors = new List<String>();
        }

        public void execute(Database.BatchableContext info, List<Custom_Object__c> scope) {

            List<Custom_Object__c> someObjectsToUpdate = new List<Custom_Object__c>();
            // do some business logic
            ...

            List<Database.SaveResult> objectSaveResults = Database.update( someObjectsToUpdate, false );
            for( Integer index = 0; index < objectSaveResults.size(); index++ ) {
                if( !objectSaveResults[index].isSuccess() ) {
                    for( Database.Error anError : objectSaveResults[index].getErrors() ) {
                        this.errors.add( someObjectsToUpdate[index].Id + ': ' + anError.getMessage() );
                    }
                }
            }
        }

        public void finish(Database.BatchableContext bc) {

            if( !this.errors.isEmpty() ) {
                // prep email for send
                ...

                mail.setPlainTextBody( 'Errors:\n' + String.join( this.errors, '\n' ) );

                // send email
                ...
            }
        }
    }
```

- There is a minor, but important distinction to make between unhandled Exceptions that happen (which send Salesforce emails) and handled Exceptions displayed to the User (e.g. validation rule messages from related objects when a User saves a record). While in both situations the end-user will likely not be able to resolve the error without escalating the issue to another resource, the intent of the error is drastically different.
    + An error brought about by an Apex crash (`Null-Pointer Exception`, `Type Exception`) would send an automated email to administrators in the Salesforce instance, prompting the need for an Apex resource to investigate and resolve the issue- the code is not handling a particular issue, encounters invalid code and needs to be corrected. The error was __unexpected__, since it did not come up during testing or requirements gathering. These messages are often ugly and may also expose configuration or filenames which would reflect poorly on the original development group. Even if the code was not developed by us, it is not good practice to have error messages reflect poorly upon anyone in the ecosystem.

    + However, a handled exception that is brought about by- for example- a validation rule does not necessarily need an Apex resource to be notified, and data in the org needs to be corrected by one or more individuals- the code is still working as expected as it was defined and no Apex resource is needed to correct the issue. No automated Salesforce email is sent out to administrators, since nothing in the configuration or code is crashing. The error was __intentionally__ created to force users to behave a certain way.

## Queries

- Static queries (`[SELECT Id FROM Opportunity]`) are almost always preferable to dynamic queries (`Database.query('SELECT Id FROM Opportunity')`). Keep in mind that dynamic queries are effectively the only way to create a query for an arbitrary set of fields, and their use cannot be avoided for that kind of feature.
    - Static queries check for syntax and fields at compile-time, so any errors can be quickly corrected. Dynamic queries cannot be checked since they are arbitrary strings, so it is only at run-time that issues can be caught.
    - Dynamic queries cannot evaluate expressions of any kind, so bind variables in dynamic queries must be locally available. That means external class variables cannot be accessed, and a local copy of the values must be made whenever the query is executed.
    + Static queries are less susceptible to query injection.
    + Try to be as restrictive as possible when querying. Refrain from querying more records than necessary.
    + Always try to include an indexed field when performing queries. Also, queries should ALWAYS include a filter (except maybe in tests). An unfiltered query is usually suspicious.
    + Although unlikely, avoid using __only__ `NOT`s (`!=`) in queries. Evaluate whether it would be preferable to perform two queries one after another than to use a single query composed only of `NOT` statements.
- When using Custom Settings, prioritise using the `getAll` method to retrieve records instead of using queries. Filtering and processing the records in-memory is preferable over using a query, even if using a query may be more legible.
    + In situations where complex or heavy filtering is needed, it may be more preferable and acceptable to use an additional query instead.

## Triggers

- There should be little to no functionality within bodies of triggers themselves. There should be no DML statements within the triggers.
- Business logic should be delegated to `Helper` or `Services` classes (naming is flexible), grouped by object.
- Avoid using `TriggerHandler` patterns. They often provide little to no value since often they just repeat the Trigger context within a class.

```
    trigger Opportunity on Opportunity (before insert, before update, after update) {

        if( Trigger.isBefore ) {

            if( Trigger.isInsert ) {

                OpportunityServices.relateToAssociatedObject( trigger.new );
            } else if( Trigger.isUpdate ) {

                OpportunityServices.relateToAssociatedObject( trigger.new, trigger.oldMap );
            }
        }
        else if( Trigger.isAfter ) {
            
            if( Trigger.isUpdate ) {

                OpportunityServices.updateTotalsOnChildren( trigger.new, trigger.oldMap );
            }
        }
    }

    public class OpportunityServices {

        public static void relateToAssociatedObject( List<Opportunity> incomingOpportunities ) {
            ...
        }

        public static void relateToAssociatedObject( List<Opportunity> incomingOpportunities,
                                                     Map<Id, Opportunity> oldOpportunities ) {
            ...
        }

        public static void updateTotalsOnChildren( List<Opportunity> updatedOpportunities,
                                                   Map<Id, Opportunity> oldOpportunities ) {
            ...
        }
    }
```

## Batches

- When possible, include the scheduling logic within the batch itself. If the schedule functionality is only necessary to execute an instance of the batch, it is not valuable to keep the functionality in a separate file. No matter where the schedule method is implemented, it must be tested.
- Errors from DML operations in the batch should be aggregated into a property on the batch, and then should be sent to a relevant User (usually the creator of the schedule) in an email when the batch is finished processing (see *Error Handling* section above).

## Testing

#### *Functional Testing*

- Although it is up to project managers to determine whether or not a feature is complete and ready to be turned over to the client, it is just as important for developers to run basic tests before turning work over to others internally for testing.
- When possible, get test scripts that the project managers are using to verify that specifies project success criteria. They serve as a good starting point as to what kind of interactions are necessary in the feature, and are great for creating compliant unit tests.
- If it is within reason and does not disrupt others in the instance to create and modify records (sending emails to users, triggering edits of large sets of data, etc.), do so in order to run your code to catch any immediate mistakes.
- It is generally not advisable to just turn over code without first opening the relevant page, running the relevant pages, executing batches, etc.

#### *Unit Tests*

- UNIT TESTS ARE IMPORTANT as a measure of accountability and also completion.
    + For new development, unit tests serve to verify that business requirements are being adhered to, as long as the tests are properly constructed.
    + When refactoring, well-constructed tests with good coverage can serve to verify that functionality has not been negatively affected when implementation details are changed- such as when blocks of code or functions get optimized.
    + In cases of production failures, unit tests can serve to quickly pinpoint problem areas affected by changes in the environment. Without tests, administrators may only be made aware of code issues when catastrophic errors are encountered or when individuals happen to notice errors in data, which may not be until much later.
- Functionality is not considered complete until sufficient unit tests are created that both serve as coverage as well as validation that the requirements were built to specifications.
- Any bugs and issues that come up (edge cases or unexpected input) should be reflected as new unit tests or modifications that incorporate the new situations.
    + For instance, if a new edge case was brought up due to certain input from a record, there should be a test written where the setup reflects that record getting created with that input. Initially, the unit tests should fail, only passing after the appropriate fixes are applied to handle that edge case.
- A good rule of thumb is that there should be approximately as many tests as there are functions being created for a requirement. That said, it is not a correlation, and it is not sufficient to only have as many tests as there are functions.

```
    @isTest
    private class OpportunityServicesTest {

        static final Integer NUM_OPPORTUNITIES = 25;
        static final String TEST_NEW_STAGE = 'Qualified';

        static List<Opportunity> testOpportunities;

        @testSetup
        static void setup() {
            TestUtils.createOpportunities( NUM_OPPORTUNITIES, false );
        }

        static void requerySetupData() {
            testOpportunities = [ SELECT Id FROM Opportunity ];
        }

        static testMethod void testOpportunityUpdate_ShouldUpdateSomething() {
            requerySetupData();

            // some test data modifications
            for( Opportunity anOpportunity : testOpportunities ) {
                anOpportunity.Stage = TEST_NEW_STAGE;
            }

            Test.startTest();

                update testOpportunities;

            Test.stopTest();

            List<Opportunity> updatedOpportunities = [ SELECT Id, Some_Field__c FROM Opportunity ];
            // size assertion
            System.assertEquals( NUM_OPPORTUNITIES, updatedOpportunities.size(),
                                 'There should be as many Opportunities retrieved as created' );
            for( Opportunity anOpportunity : updatedOpportunities ) {
                // more assertions
                ...
            } 
        }
    }
```