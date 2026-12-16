# Test
Test


$folder = "E:\MyFolder"
$out    = "E:\emails.csv"

Get-ChildItem $folder -Recurse -File |
  Select-String -Pattern '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' -AllMatches |
  ForEach-Object {
    $file = $_.Path
    $_.Matches | ForEach-Object {
      [pscustomobject]@{ Email = $_.Value.ToLower(); File = $file }
    }
  } |
  Sort-Object Email, File -Unique |
  Export-Csv $out -NoTypeInformation -Encoding UTF8
