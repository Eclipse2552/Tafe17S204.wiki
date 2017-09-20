Below is a quick summary of what I (Matt Palmer) did to get his code working. This assumes that the original code has been cloned from GitHub, and has been loaded into Visual Studio. This is quick and dirty, but hopefully might help if there are any problems.

1) Shell.xaml contains the code where the modifications first have to occur. I placed my own icon and link by copying and modifying code in this xaml text file. Each button already made is labelled with comments, and is easy to identify. I copied 'Wish List botton' and pasted it just after this button. Details that had to be changed were...
- Changed PageType from "views:WishListPage" to "views:ContactDetailsPage" (made this page later).
- Changed Symbol to one more appropriate to what I was doing. In this case changed from "WishList" to "Contact".
- Changed Text from "WishList" to "Contact Details".

2) Under Models, I created a new class called ContactDetails using the attributes assigned to me. This is the easiest part. Need one primary key which autoincrements called ID, and the rest. In my case they were FirstName, LastName and Phone. The other templates can be used as reference.

3) Created a new view called ContactDetailsPags.xaml under the Views folder with the rest. To make things simple, I cut and pasted the whole xaml contents of WishListPage.xaml and placed it into ContactDetailsPage with these modifications
- Under Page I changed x:Class to "StartFinance.Views.ContactDetailsPage".
- Under Page.Resources, changed x:Key="WishListDataViews" to "ContactDetailsDataViews" - This requires futher modifications down the xaml file, but isn't a big deal and is neater.
- In the resource I placed binding to my ContactDetails class attributes, similar to what is already in WishListPage.xaml

4) After this there is a whole lot of code that can be safely ignored up until the comment 'Page Conetents start here'. This is where I modified the code to make my GUI contribution
- Changed PivotItem Header to "Add Contact"
- Changed Grid.RowDefinitions Height to "300", to fit my fields.
- Inserted my own TextBoxes in the StackPanel to match those of my ContactDetails class. In my case I made three called "_FirstName", "_LastName" and "_Phone". These were needed for the code.
- Modified the ListView to ContactsView
- Under "primary commands" are links to click events for the buttons at the base of the program. Under Add and Edit I changed the labels to appropriate ones, then changed the Click link to "AddContact_Click" and "DeleteContact_Click" respectively.

5) The code behind ContactDetailsPage.xaml.cs needs some modification. Again I cloned the code from WishListPage.xaml.cs. My code is uploaded to feat_ContactDetails branch if you want to check it out (it has some extra stuff in it for modifying CustomerDetails as well).
- Modified the name of the partial class to ContactDetailsPage.
- Made sure the constructor had the correct name (ContactDetailsPage).
- Under Results method, Changed WishListView to ContactsView to match changes xaml code. Modified angle brackets to containt ContactDetails as well
- Changed AddWish_Click to AddContact_Click
- Modified code to complain if empty fields present, and to insert record if all fields are full
- Changed DeleteWish_Click to DeleteItem_Click
- Changed any WishList to ContactDetails

Hopefully this should be enough to get some code working. Also, I might have done all this completely wrong so take all this advice with a grain of salt.