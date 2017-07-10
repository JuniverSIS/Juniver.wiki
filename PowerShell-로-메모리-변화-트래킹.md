```
while (1)
{
    Get-WMIObject Win32_Process -Filter "Name='Front.exe'" | Select Name,CommandLine,@{n="WorkingSetSize(gb)";e={[math]::Round($_.WorkingSetSize/1gb, 3)}}, @{n="Private Memory(gb)";e={[math]::Round($_.PrivatePageCount/1gb, 3)}}
    Start-Sleep -s 10
}
```