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


while (1)
{
   Get-WmiObject Win32_Processor -ComputerName dylanjang-pc4 | 
        Select  @{n="DateTime(UTC+0)";e={[DateTime]::UtcNow.ToString('u').Replace('Z', '')}} `
                , @{n="CPU(%)";e={($_.LoadPercentage)}}

    Start-Sleep -s 5
}
```