For this project Access Control was implemented based on the labelling of the data objects by a classification scheme. This is a practice recommended by the ISO 27001 standard. In our case those labels are: Public, Restricted, Internal and Owner.

**Public:** anyone can have access to it.

**Restricted:** Only authenticated users can access it. In case its role is 'staff', it can only read objects that belong to its county, whether they are their owner or not. In case the operation is 'write', the staff user can only do it as long he is the owner of the object. The other users, 'admins' and 'users' can read and write only if they own the object.

**Internal:** Only system components and administrators have access to these objects.

**Owner:** Only the owner can have 'write' and 'read' access to it.

#### Access Control Diagram

![](https://github.com/life-payt/paytportal/blob/master/diagrams/access_control.png)

To each database there is a mapping of all data objects and a label given to it. The administrators can change its label and therefore change to access control policy that its method applies. For example, the method 'get_email' return the field 'email' from the users table. The 'email' is labelled 'restricted', which means that 'staff' and 'users' can read it, and 'users' that own it can write it. 

This information about the labels is stored in the 'policies' table for each database and the association between the policy and the method is stored in the table 'functions'. Besides linking the method to a data object, it also saves the operation it executes. In this case 'get_email' is 'read'. For this example the entries in both tables would be:

**Functions**

'get_email' - 'users.email' - 'r'

**Policies**

'users.email' - 'restricted'

This information stored in the database generates a memory stored JSON Object for faster access which contains the policy a given method has.