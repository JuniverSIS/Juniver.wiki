```
while (1)
{
    Get-WMIObject Win32_Process -Filter "Name='Front.exe'" | 
        Select  @{n="DateTime(UTC+0)";e={[DateTime]::UtcNow.ToString('u').Replace('Z', '')}} `
                , Name `
                , @{n="WorkingSetSize(gb)";e={[math]::Round($_.WorkingSetSize/1gb, 2)}} `
                , @{n="Private Memory(gb)";e={[math]::Round($_.PrivatePageCount/1gb, 2)}}

    Start-Sleep -s 300
}

```