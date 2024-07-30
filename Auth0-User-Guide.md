If your app uses Auth0 for authorization and authentication, you can find answers here on how to tweak it.

# How do I add / remove a user?
1. Login to Auth0 (auth0.com)
2.On the left sidebar, click User Management and select the sub-item "Users"
![Auth0 Sidebar](https://lh4.googleusercontent.com/7RiG4DKivgmM7P30KdWfj0A43kX5_fwogicuBCSh3Q59DndEo8nm07Pkgb6BMK8z_CXvOlnlDzUyuABrMFtuTC0pk9iHTttSHwIzid0UJJiiLhhy_m2_nNz6t4BbAnbl8g=w1280)
3. Click the "Create User" button in the top right and complete the form that appears
![Create User Button](https://lh3.googleusercontent.com/vhjGReP-Ehi5TfQboDvYe7W-ER_nXtpWISB0tfRIec5Phb7eIvfmYMMW8r32KN5C0xSk2i9crLc5pT3DZQxHSGoEZyyyhXeGrIiRvqsCoA9948poxohwiAAQYGh31KXLRA=w1280)
4. Add permissions to the user by clicking on the user and going to the "Roles" tab and clicking the "Assign Roles" button
![Roles Tab](https://lh3.googleusercontent.com/vRyX8tz2IBOahjdPZpv3Bp4V0i4wLzoHduOY_G9U06Pw8Fou5tr7O8ZLZGPnYnRe5dJ4p7vyIhxJR_OEYh_JJbF27MKRbznULnVuVDYRqbh9p-o3Ca4m3IKAYb-dkmeTNQ=w1280)
5. Choose the role you want (see below for descriptions of roles)

# How do I unlock a user?
1. Navigate to User Management -> Users (see above)
2. Find the blocked user in the list (you can use the search bar if you don't immediately see them) and click on them
3. Click "Unblock for all IPs" in the "Actions" menu
![Unblock User](https://lh4.googleusercontent.com/dTMoFhLIqr5WKh5cpFz09EiTRBuZVFjZBu8Ic0l2XA7_o-FWBpmKzBiGbw9gCYd_XwPn9SOXlirIh0s93U8mmEvruHLNq-0jc9mdT61D1FN5oKolCcI7VTryXFc2aTzqOg=w1280)

# What are the roles we support?
- Deputy-Police-Monitor - can do anything in the app
- Police-Monitor-Employee
  - Can do the following:
    - View anonymized data
    - add tags to cases
    - archive cases
    - create cases
    - edit cases
    - view case history
    - create case notes
    - begin a referral letter
    - update and delete tags
  - But Can't:
    - access the admin portal
    - export audits
    - review and approval referral letters
- Untrusted-Data-Manipulator - Can do everything that Police-Monitor-Employee can but can't view anonymized data
These roles can be updated by choosing User-Management -> Roles in Auth0