file://C:/Windows/System32/cmd.exe


file:///C:/Windows/System32/WindowsPowerShell/v1.0/powershell.exe



$ErrorActionPreference='Stop'; Add-Type -AssemblyName System.DirectoryServices.Protocols; $w=[string][char]42; $r=[ADSI]"LDAP://RootDSE"; $c=[System.DirectoryServices.Protocols.LdapConnection]::new([string]$r.dnsHostName[0]); $c.SessionOptions.ProtocolVersion=3; $c.SessionOptions.ReferralChasing="None"; $c.Bind(); & {foreach($n in $r.namingContexts){$q=[System.DirectoryServices.Protocols.SearchRequest]::new([string]$n,"(objectClass=$w)","Subtree",[string[]]@($w)); $p=[System.DirectoryServices.Protocols.PageResultRequestControl]::new(100); [void]$q.Controls.Add($p); do{Start-Sleep -Milliseconds 1000; $res=$c.SendRequest($q); foreach($e in $res.Entries){$h=@{DistinguishedName=$e.DistinguishedName}; foreach($a in $e.Attributes.AttributeNames){$h[$a]=@($e.Attributes[$a])}; $h | ConvertTo-Json -Depth 10 -Compress}; $pc=$res.Controls | Where-Object {$_ -is [System.DirectoryServices.Protocols.PageResultResponseControl]}; if(!$pc){throw "Missing LDAP paging control"}; $p.Cookie=$pc.Cookie}while($p.Cookie.Length -gt 0)}} | Set-Content -Encoding UTF8 "C:\Users\kaghazian.sohrab\Desktop\AD_Objects.jsonl"; $c.Dispose()


1
