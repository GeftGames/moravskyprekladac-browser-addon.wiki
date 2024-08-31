## Typ překládání
### textNodeId
- mělo by jít o nejbezpečnější způsob z hlediska zásahů do stránky
- Funguje na principu `ze všech elementů stránek vyber innerText a to přelož`

### simpleDimpleReplace
- jednoduchý způsob, ale znefunukční některé prvky
- Funguje na principu `document.body=Translate(document.body)`