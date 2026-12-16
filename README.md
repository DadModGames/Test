# Test
Test


$folder = "E:\MyFolder"
$out    = "E:\emails.csv"

Get-ChildItem -Recurse -File -Exclude *.zip | Select-String '[\w.%+-]+@([\w-]+\.)+[a-z]{2,}' -AllMatches | ForEach-Object Matches | Select-Object Value | Sort-Object Value -Unique | Export-Csv "..\emails.csv" -NoTypeInformation
