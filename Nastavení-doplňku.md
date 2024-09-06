## Aktivováno
- je-li aktivováno funguje překládání nebo překlad přes kontextovou nabídku myši
- alternativa k aktivaci ve Správci doplňků prohlížeče
- je-li **Aktivováno** nastaveno na NE, vzhled doplňku je šedý

## Typ překládání
### textNodeId
- mělo by jít o nejbezpečnější způsob z hlediska zásahů do stránky
- Funguje na principu `ze všech elementů stránek vyber innerText a to přelož`
- výchozí

### simpleDimpleReplace
- jednoduchý způsob, ale znefunukční některé prvky. Stránka se stane více statickou - u wikipedie apod. to tolik nevadí ty nemají moc javascriptu.
- Funguje na principu `document.body=Translate(document.body)`

## Opakovaný překlad
- (textNodeId) Automaticky každou periodu znovu přeloží dosud nepřeložené data
- (simpleDimpleReplace) ?

## Překládat pouze české stránky
- jenom ty stránky co mají atribut `lang="cs"` v `<html>` (většina stránek v češtině má atribut `lang`)
- doplněk umí překládat jenom z češtiny

## Z menu myši
- Označit text na stránce, pravým tlačítkem myši kliknout na text a zvolit "Přeložit označený text"
- Překládání funguje pouze, když je doplněk aktivován