# Algemeen
Een goed geolied development proces is niet nieuw. In de loop van de decennia zijn er redelijk beproefde methoden beschikbaar. We gebruiken voor BrouwHulp de gangbare GitHub workflow met 1 toevoeging: wij gebruiken een development branch voor de unstable release.

# Branches
## Master
De master branche bevat altijd de 'stable release' oftewel de productieversie. Met deze versie beloven we gebruikers dat ze zonder kleerscheuren een brouwdag succesvol kunnen voorbereiden en uitvoeren. De stable versie is altijd uitvoerig getest door beta-testers. 

## Development
De development branch is waar de laatste 'unstable release' zich bevindt. In deze versie vinden gebruikers de laatste features en bugfixes, maar een stabiele ervaring is niet gegarandeerd. In de development branch stoppen we alleen opgelost bugs en features die in sub-branches individueel uitvoerig zijn getest. Er mag NIET actief in de development branch worden ontwikkeld. Dus GEEN individuele push/commits naar development! 

## Feature / bug branches
Per bug of feature die je wilt gaan oplossen maak je een feature- of bugbranch aan. Deze geef je een logische naam met daarin het nummer van de bug of branch. Bijvoorbeeld: 8-referentiele-integriteit.
Pas als je de HELE bug hebt opgelost of de feature geimplementeerd doe je een "pull request". Daarmee doe je een verzoek aan anderen om je oplossing te testen. Als deze door meer dan 1 persoon wordt goedgekeurd dan is het request 'approved' en wordt deze gemerged naar de development branch. 

# Extra informatie
Meer informatie over hoe dit allemaal werkt vind je hier: https://guides.github.com/introduction/flow/
LET OP! In deze documentatie is er sprake van terug mergen vanuit feature- en bugbranches naar master. Dat doen wij niet, dus overal waar je 'master' leest mag je dit vervangen door 'development'.