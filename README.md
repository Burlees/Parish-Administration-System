# Parish-Administration-System
A Windows program for a parish office: members, pledges, statements, letters and e-mail, kept on the parish's own computer.
Download ParishAdministrationSystem.msi under Assets below, then double-click it.

**How to install**

1. Double-click ParishAdministrationSystem.msi. Windows asks for permission; an administrator may need to type a password.
2. The installer is not signed yet, so your browser may warn about the file (choose Keep), and Windows may show a blue "Windows protected your PC" screen: click More info, then Run anyway.
3. Follow the screens. The program is then on the desktop and in the Start menu, with the manuals.
4. The first time you start it, it asks for your parish details.

Installing a newer version over an older one keeps your records.

Needs Windows 10 (64-bit, version 1607 or later) or Windows 11. No server is needed: the records stay on your own computer, in %APPDATA%\ChurchAdmin. Make a backup regularly (Admin Management > Backup) and keep it on a drive that is not inside the computer.

**New in 5.23.1**

- If something unexpected goes wrong, the program writes it to error_log.txt in %APPDATA%\ChurchAdmin and shows a short message.
- Only one copy of the program can be open at a time.
- The safety copy made before a CSV import is saved in the SafetyBackups folder.
- Includes the Database Health tab (5.23.0) and the "No e-mail" tick box on the Registration Form (5.22.0).
