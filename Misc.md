#Misc 1

Bij een bedrijf is de naming convention voor inlognamen: eerste 3 letters voornaam en eerste 3 letters achternaam + volgnummer. De inlognaam moet wel uniek zijn. Zoek de eerste unieke inlognaam.


```Powershell
# naming convention: eerste 3 letters voornaam en eerste 3 letters achternaam + volgnummer
# $sam = ($first_name.Substring(0,3) + $last_name.Substring(0,3)).ToLower()

$first_name = 'Pieter'
$last_name = 'Jansen'

$users = "piejan1","piejan2","piejan3","janjan1"
$result = $false
$x = 1
while ($result -eq $false) {

<#   schrijf deze code #> 


}
$result
$sam
```

Hints:
Check een array: $users -contains "Naam" of $users -notcontains "Naam"


![](http://2.bp.blogspot.com/-4ObIUYYC1pI/VqhGOwe69rI/AAAAAAAAJTc/SKWsea9PdEc/s1600/Screen%2BShot%2B2559-01-27%2Bat%2B11.22.15.png)











## Spoiler

1. Stel eerst de inlognaam samen
```Powershell
$prefix = ($first_name.Substring(0,3) + $last_name.Substring(0,3)).ToLower()
$sam = $prefix + $x
```

2.Check of de inlognaam voorkomt in de array 

```Powershell
$result = $users -notcontains $sam
```
3.Increment het volgnummer op

```Powershell
$x++
```
