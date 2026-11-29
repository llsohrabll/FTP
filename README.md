file://C:/Windows/System32/cmd.exe


file:///C:/Windows/System32/WindowsPowerShell/v1.0/powershell.exe



$r=[ADSI]"LDAP://RootDSE"; & {foreach($n in $r.namingContexts){$s=New-Object System.DirectoryServices.DirectorySearcher([ADSI]("LDAP://"+$r.dnsHostName[0]+"/"+$n)); $s.Filter="(objectClass=*)"; $s.SearchScope="Subtree"; $s.PageSize=1000; $s.SizeLimit=0; foreach($o in $s.FindAll()){$p=@{}; foreach($k in $o.Properties.PropertyNames){$p[$k]=@($o.Properties[$k])}; $p | ConvertTo-Json -Depth 10 -Compress; Start-Sleep -Milliseconds 1000}}} | Set-Content -Encoding UTF8 "C:\Users\kaghazian.sohrab\Desktop\AD_Objects.jsonl"
