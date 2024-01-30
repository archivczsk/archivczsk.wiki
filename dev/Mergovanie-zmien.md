## Ako mergovať zmeny medzi main a testing vetvou

Akékoľvek zmeny v jednotlivých vetvách je potrebné navzájom mergovať pomocou git nástrojov a je potrebné dbať na to, aby sa jednotlivé vetvy navzájom nerozišli. Ideálny prípad je robiť vývoj v samostatnom branchi a keď je doplnok hotový, tak spraviť rebase a následne merge do vetvy testing. V čo najväčšej miere je potrebné využívať fast-forward a dbať na to, aby git história bola prehľadná a zmysluplná (so zmysluplnými commit komentármi).

### Príklad postupu:
Predpokladom je, že zmenu sú už aplikované v testing vetve podľa postupu vyššie a chceme ich preniesť aj do main vetvy:
- Prepneme sa do main vetvy
>git checkout main
- Mergneme zmeny z testing do main
>git merge testing
- Vydáme zmeny von, aby si ich užívatelia vedeli stiahnuť (ponúklo im to aktualizáciu)
>git push
