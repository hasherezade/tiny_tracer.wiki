You can use the menu `Run with PIN (Tiny Tracer) - as Administrator` to elevate the traced app.

![PIN Admin context menu](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/admin_menu.png)

*If you don't see this menu, you need to update the Tiny Tracer, then delete the menus by the script `delete_menu.reg`, and add them again (the updated version) by `add_menu.reg`. Read more about [the installation](https://github.com/hasherezade/tiny_tracer/wiki/Installation).*

## Troubleshooting

It may happen that your system's settings prevent from running the tracer as an Administrator. In such case, you will find the error description on the console. For example:

```
1327: Account restrictions are preventing this user from signing in. [...]
```

Make sure that your Administrator account is enabled in the group policy, otherwise this feature won't work. 

#### Example: Windows 10

In Group Policy Editor, select:

+ `Computer Configuration` -> `Windows Settings` -> `Security Settings` -> `Local Policies` -> `Security Options` 
  + ` Accounts: Administrator account status`:`Enabled`

Depending on your specific error, you may also need some other changes in the group policy.
