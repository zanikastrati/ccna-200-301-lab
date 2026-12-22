# Rregulla PowerShell & Git (ccna-200-301-lab)

Kur kërkoj komandë PowerShell për git push ose përditësim dokumentacioni:
- Kthe NJË bllok të vetëm PowerShell 5.1 të plotë, pa tekst ose etiketa jashtë tij.
- Përdor here-string me thonjëza teke (@' ... '@), ku '@ është në rresht të vetëm në kolonën e parë.
- Brenda markdown-it përdor ~~~cisco ... ~~~ (kurrë tre backticks brenda skriptit).
- Ruaj me UTF-8 pa BOM ([System.IO.File]::WriteAllText / AppendAllText me UTF8Encoding($false)).
- Për README.md ekzistues përdor AppendAllText me mbrojtje kundër dyfishimit.
- Përfundo me git add, git commit, git pull --rebase --autostash origin main, git push origin main dhe git status.
- Mbaj shqipen me termat teknikë në anglisht dhe shëno [DUHET KONFIRMUAR] për çdo detaj të paverifikuar.