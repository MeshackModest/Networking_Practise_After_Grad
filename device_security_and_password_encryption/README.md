**Device Security and Password Encryption**

**1. Project Overview**

In this lab I configured basic security settings on a router and switch using Cisco Packet Tracer.

The objective was to change device hostnames, configure console passwords, encrypt passwords, configure privileged EXEC mode passwords, and verify the password configuration using the running configuration.

**2. Project Objectives**

- Change the hostname of the router and switch.
- Configure a console password on both devices.
- Test console password access from user EXEC mode.
- View configured passwords in the running configuration.
- Encrypt current and future passwords.
- Configure an encrypted privileged EXEC mode password.
- Verify password security settings on both devices.
- Save the running configuration.

**3. Tools and Technologies**

- Cisco Packet Tracer
- Router
- Switch
- PCs
- Console cable
- Cisco IOS commands
- Password encryption

**4. Configuration Tasks Completed**

- Changed the router hostname to `R1`.
- Changed the switch hostname to `SW1`.
- Configured the console password as `CCNA` on both devices.
- Configured `login` on the console line to require the password.
- Used `service password-encryption` to encrypt passwords in the configuration.
- Configured the privileged EXEC mode password using `enable secret Cisco`.
- Tested access to privileged EXEC mode using the configured password.
- Verified the configured passwords using the `show running-config` command.
- Saved the running configuration to the startup configuration.

**5. Password Encryption**

The console password configured with `service password-encryption` uses Cisco Type 7 encryption.

The `enable secret` password uses a stronger encrypted hash. In Packet Tracer, it is commonly shown as Type 5 encryption.

**6. Project Files**

- `Device_Security_and_Password_Encryption.pkt` - Editable Packet Tracer simulation containing the router, switch, PCs, hostname configuration, and password security settings.
