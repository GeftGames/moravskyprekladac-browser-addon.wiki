## Typ překládání
### textNodeId
- mělo by jít o nejbezpečnější způsob z hlediska zásahů do stránky
- Funguje na principu `ze všech elementů stránek vyber innerText a to přelož`
- výchozí

### simpleDimpleReplace
- jednoduchý způsob, ale znefunukční některé prvky. Stránka se stane více statickou - u wikipedie apod. to tolik nevadí ty nemají moc javascriptu.
- Funguje na principu `document.body=Translate(document.body)`