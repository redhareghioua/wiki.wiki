# Creating Azure AD AUs


Azure AD AUs are used in scenarios where granular administrative control is required.

The easiest way to explain AUs is by using a scenario. A company called Contoso is a worldwide organization with users across 11 countries. Contoso has decided that each country is responsible for its own users from an administrative point of view. That is where Azure AD AUs come in handy. With AUs, Contoso can group users per country and assign administrators that only have control over these users and cannot administrate users in other countries.

The following diagram displays a high-level overview of how AUs work in the same tenant across different departments. The following example is based on different regions:

![image](https://github.com/redhareghioua/wiki/assets/7487373/557af4af-dc5b-4f3d-ac4e-cf76d87a490a)
Figure 1.8 – An AU overview displaying the separation of users for US sales and UK sales

## The following roles can be assigned within an AU

| Role |
|---|
| Authentication administrator |
| Groups administrator|
| Help desk administrator|
| License administrator|
| Password administrator|
| User administratorImportant NoteGroups can be added to the AU as an object; therefore, any user within the group is not automatically part of the AU.|



Now, let's go ahead and create an AU via the Azure portal:

1- Navigate to the Azure portal by opening a web browser and browsing to https://portal.azure.com/.
2- In the left-hand menu, select Azure Active Directory.
3- Under the Manage blade of Azure AD in the left-hand menu, select Administrative units and click on + Add:
![image](https://github.com/redhareghioua/wiki/assets/7487373/0aec950b-e78b-4366-aec4-044c6aa51f8a)

Figure 1.9 – The AU blade within Azure AD

4- Enter a name for the group. I'm using South Africa Users. In the Description field, it is best practice to add a brief description of what this AU is going to be used for:
![image](https://github.com/redhareghioua/wiki/assets/7487373/ebd8b704-c75c-4e1a-b1a4-160b6e10af91)

Figure 1.10 – The creation blade for an AU

5- Next, under Assign roles, add the users that you want to be administrators based on the available roles. Then, select Password administrator and choose PacktUser1.
6- Click on Review + create:
![image](https://github.com/redhareghioua/wiki/assets/7487373/9d5fb842-61cb-4275-a90c-eb82ab916466)

Figure 1.11 – The AU summary page

7- The next step is to add all the users you want PacktUser1 to manage; in our case, we need to add PacktUser1, PacktUser2, and PacktUser3. On the left-hand side, under Manage, click on Add member and select the members:
![image](https://github.com/redhareghioua/wiki/assets/7487373/4dc7f229-c461-45c3-a7c7-0c876bc338d0)

Figure 1.12 – Adding users to the AU

8- Now you will see that all three users have been added to the AU:
![image](https://github.com/redhareghioua/wiki/assets/7487373/d4248b6a-611e-462c-91d1-b395d721ba5f)

Figure 1.13 – Displaying the users added to the AU

9- You can now log in with PacktUser1, and you should be able to reset the password of PacktUser2.
Important Note

Remember, you need to assign an Azure AD P1 license to administrators within the AU.