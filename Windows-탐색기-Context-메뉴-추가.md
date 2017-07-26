https://www.howtogeek.com/107965/how-to-add-any-application-shortcut-to-windows-explorers-context-menu/

```
regedit_hoo_wintail.reg
```

```
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\*\shell\Hoo WinTail]
@="View Hoo &WinTail"

[HKEY_CLASSES_ROOT\*\shell\Hoo WinTail\Command]
@="D:\\Tools\\wintail.exe %1"
```
