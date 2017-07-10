PowerShell ISE 에서 실행

```
$rid = 999900002367
$path = "E:\Work\20170708\BountyTI\Transactions_7-3_winloss.xml"
[xml]$xml = Get-Content $path


foreach ($td in $xml.Transactions.TransactionData) {
    $td.RequestId = $rid.ToString()
    $rid = $rid + 1
}

$xml.Save($path)
```