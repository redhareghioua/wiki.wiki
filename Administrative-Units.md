# Creating Azure AD AUs


Azure AD AUs are used in scenarios where granular administrative control is required.

The easiest way to explain AUs is by using a scenario. A company called Contoso is a worldwide organization with users across 11 countries. Contoso has decided that each country is responsible for its own users from an administrative point of view. That is where Azure AD AUs come in handy. With AUs, Contoso can group users per country and assign administrators that only have control over these users and cannot administrate users in other countries.

The following diagram displays a high-level overview of how AUs work in the same tenant across different departments. The following example is based on different regions:

![image](https://github.com/redhareghioua/wiki/assets/7487373/557af4af-dc5b-4f3d-ac4e-cf76d87a490a)

## The following roles can be assigned within an AU

| Role |
|---|
| Authentication administrator |
| Groups administrator|
| Help desk administrator|
| License administrator|
| Password administrator|
| User administratorImportant NoteGroups can be added to the AU as an object; therefore, any user within the group is not automatically part of the AU.|