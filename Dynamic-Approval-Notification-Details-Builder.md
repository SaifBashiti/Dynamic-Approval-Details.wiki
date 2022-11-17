Welcome to the Dynamic-Approval-Details Builder wiki!

**Problem Introduction**
***

Sometimes you need to make the approval notification show some details from the request, in order to help the approver to take the right action on the approval! showing the description and order number column on the approval notification, in another case you need to show description and price, so I believe This kind of requirement comes with many troubles like creating many of email script for each request type, and many of email notifications to handle this requirement.

**Solution**

***

Simply, after you commit my update set you will be able to interact with two main tables:

1. Dynamic Approval Table Definitions: Where you can define the type of the table.
1. Dynamic Approval Columns Definitions: Where you can link the columns & variables with the table definition.

### First Step

* Open Dynamic Approval Table Definitions module,then create new record and select the type of your target table(Catalog Item,Record Producer,Generic Custom Back-end table).

![image](https://user-images.githubusercontent.com/39682530/202448301-c0bfe619-55f8-4941-b072-3c24f7eee888.png)

* After submitting the record, click new record in the related list dynamic approval columns definitions in order to insert a new column, select the Label, Technical Name,Order, finally if you are dealing with variables instead of normal column, just check mark the variable field on the form, you should define all your target columns & variables.





