# Apply for a Conference

## About

Munity offers different ways that the users can use to apply for a conference. 

### Closed
It is not possible to apply for this role. This could be because someone already uses it or because you dont want users to be able to apply for it.

### Direct Application
The user is able to directly apply for a certain role like the "Delegate of Germany" in the "General Assembly". Using the Direct application is best used, when you have just one user inside a certain role. For example the Secretary General.

### Category Application
The categoryApplication looks into the pool of all roles that are from the same type and you can apply for any one of them. For Example when you have the RoleType of PressRole the ApplicationState _Category Application_ will apply for all of the available types of press-roles (TV, Print and Online) for example. This can be helpful if you want your conference to have a some form of media but cannot yet decide on what form you will use and you are going to order the applications into different roles later.

### Registration
When setting a role ApplicationState to Registration the role will have an access key. This key can be given to the user that should take the role. This can be helpful with Visitors/Teachers etc. were you already know which person will get this Role.

### DelegationApplication
This only works on the RoleType: __DelegateRole__. When the ApplicationState in one or more roles inside a Delegation is set to _DelegationApplciation_ the users are able to apply for all the Roles inside the Delegation at the same time. This can be useful if you have a pool of Countries inside a committee and the user should be able to apply for any of this inside the delegation. You can also use this mode when you have a delegation (for example United States of America) and you want the user to be able to apply for this country but its not necessary to pick a committee.

### Committee Application
This mode of Application will pick from Delegate Roles inside a committee that are set to this value. For Example if you set the ApplicationMode of the Delegate Roles:
* Germany in the _General Assembly_
* United Kingdom in the _General Assembly_
* United States in the _General Assembly_
to Committee Application the user will apply for all three of this roles. This can be useful when you have Countries that are not likly to be picked, but have users that want to just be inside a specific committee.

### ClosedToPublic
To apply for this role you may need to contact the project leader directly

### Custom
The will not be an automatic application possible. This mode will give you the "ApplicationValue" Text back. You can use this mode for other types of implementation when using the munity API.