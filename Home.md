# How to add/edit a user to ldap on a server with admin privileges 

In order to add/edit user to ldap, you need admin privileges on the server.

- RDP to the server
- Go to `Control Panel` -> `Administrative Tools` 
- Open `ADSI EDIT `
- Select `Action` -> `Connect to` from top left menu
- Set values on connect dialog like this and then press `OK`
  - Distinguished name: `DC={dc},DC=am,DC=mds,DC={dc},DC=com`
  - Server name: `{IP}:{Port}`

<img width="523" alt="screen shot 2016-07-15 at 9 29 31 pm" src="https://cloud.githubusercontent.com/assets/4095071/16892007/485911d8-4ad3-11e6-9b7d-798cc1ce1d2b.png">

- **If you have admin privilege** you will see list of users under the DC

<img width="1142" alt="screen shot 2016-07-15 at 9 32 32 pm" src="https://cloud.githubusercontent.com/assets/4095071/16892032/c26ed26e-4ad3-11e6-96e0-d311a19c509f.png">

- **Reset Password** Select user -> right click -> select reset password 

<img width="529" alt="screen shot 2016-07-15 at 9 37 16 pm" src="https://cloud.githubusercontent.com/assets/4095071/16892047/54e7161a-4ad4-11e6-9b04-2fd431d75a47.png">

- **Edit User Properties** Select user -> right click -> select `properties` -> select a property and edit 

<img width="592" alt="screen shot 2016-07-15 at 9 35 13 pm" src="https://cloud.githubusercontent.com/assets/4095071/16892045/43b8657e-4ad4-11e6-9b17-5a7988d4c150.png">

- **Add New User` 
  - Select `Action` -> `New` -> `Object` from top left menu 
  - Select `User` -> press `Next`
  - Insert user's `cn` value -> press `Next` 
  - Click on `More Attributes` 
  - Select property and insert the value in the text box 
  - Check `msDS-UserAccountDisabled` property to make sure it is set to `False`. Default for that is `True` `(disabled)` and user login will not be successful.
  - `employeeType` for contract users will be `CNT` whereas that of retirees will be `RET`
  
<img width="413" alt="screen shot 2016-07-15 at 9 41 43 pm" src="https://cloud.githubusercontent.com/assets/4095071/16892063/f66464e8-4ad4-11e6-9478-33a2e1af2d7f.png">

  - Click on `Finish` 
  - **Refresh** the list 
  - New added user should be on the list 


# How to just verify ldap connection to the server without admin privileges 

- RDP to the sever
- Download LdapAdmin.exe
- ### Create a new none secure connection to LDAP server 

  - Set Name: `{DC-name}`
  - Set Host: `{IP}`
  - Set Port: `{post}`
  - Select `GSS-API` 
  - Check mark `anonymous connection`
  - Leave `username` and `password` empty 

<img width="777" alt="screen shot 2016-07-15 at 7 56 43 pm" src="https://cloud.githubusercontent.com/assets/4095071/16891363/81650714-4ac6-11e6-9a80-13ee4451d536.png">

  - Click on `Test Connection`, you should get success message
  - Click on fetch DNS there should appear 3 in the list which one of them should be `DC={DC},DC=am,DC=mds,DC={DC},DC=com`

<img width="453" alt="screen shot 2016-07-15 at 7 59 27 pm" src="https://cloud.githubusercontent.com/assets/4095071/16891376/af6c4528-4ac6-11e6-8f37-d468c9175824.png">

- ### Create a SSL connection to LDAP server 

  - Set Name: `{Dc-Name}-ssl`
  - Set Host: `IP`
  - Set Port: `639`
  - Select `GSS-API` 
  - Check mark `anonymous connection`
  - Check mark `SSL`
  - Leave `username` and `password` empty 

<img width="743" alt="screen shot 2016-07-15 at 8 03 14 pm" src="https://cloud.githubusercontent.com/assets/4095071/16891418/39017f1a-4ac7-11e6-9207-f1819415a9fa.png">

  - Click on `Test Connection`, you should get success message
  - Click on fetch DNS there should appear 3 in the list which one of them should be `DC={DC},DC=am,DC=mds,DC={DC},DC=com`

<img width="453" alt="screen shot 2016-07-15 at 7 59 27 pm" src="https://cloud.githubusercontent.com/assets/4095071/16891376/af6c4528-4ac6-11e6-8f37-d468c9175824.png">





