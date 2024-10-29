# Git
## 1. Hvorfor findes Git?
Git blev skabt for at løse problemer med versionskontrol i softwareudvikling. Før Git måtte udviklere ofte arbejde på projekter alene eller sende filer manuelt mellem hinanden, hvilket førte til konflikter og besvær med at holde styr på ændringer. Git gør det muligt at holde styr på ændringer i kodefiler over tid, arbejde kollaborativt og undgå fejl i kodebasen.

## 2. Hvad gør Git, og hvorfor er det brugbart?
Git fungerer som et versionsstyringssystem, der sporer ændringer i filer og mapper. Det gør det muligt for udviklere at:
- Genskabe tidligere versioner af koden.
- Arbejde parallelt uden at overskrive hinandens arbejde.
- Have et centraliseret sted for projektets seneste version.

## 3. Hvordan bruger man Git på et projekt, når man er flere udviklere?
I stedet for at sende filer mellem udviklere, arbejder hver udvikler på deres egen kopi af projektet (lokalt). Ændringer gemmes i Git og uploades til et fælles repository, hvor andre udviklere kan hente dem. Dette sikrer, at alle arbejder på den nyeste version, og Git håndterer, hvis flere personer redigerer de samme filer.

## 4. Hvad betyder et projekt eller repository i Git?
Et repository er en projektmappe, som Git overvåger og sporer ændringer i. Repositoriet indeholder al kode, historik, og versioner af projektet, hvilket gør det muligt at genskabe enhver tilstand af projektet på et givet tidspunkt.

## 5. Hvordan arbejder Git?
Git tager "snapshots" af projektets filer ved hver ændring (commit), så man kan vende tilbage til ethvert punkt i historikken. Git gemmer kun forskellene (deltas) mellem versioner, hvilket gør det effektivt. Disse snapshots gemmes i repositoriet.

## 6. Hvad er et Commit?
Et commit er en ændring, der er blevet gemt til historikken i Git. Det er som en "checkpoint", hvor du skriver en besked, der forklarer, hvad ændringen indeholder. Commits gør det muligt at rulle tilbage til tidligere versioner.

## 7. Hvad er Branching, og hvad er Master/Main?
Branching betyder at oprette en ny "gren" fra koden, hvor man kan lave ændringer uden at påvirke hovedversionen (typisk kaldet Main eller Master). Main eller Master repræsenterer den stabile version af projektet. Branches bruges til at teste funktioner uden risiko for at ødelægge det fungerende kode.

## 8. Hvad er Merging?
Merging betyder at samle ændringer fra en branch ind i en anden, ofte fra en arbejdsbranch til Main. Dette er nyttigt, når flere udviklere har arbejdet på forskellige funktioner og ønsker at kombinere dem.

## 9. Hvad er Git Clone?
Git clone bruges til at hente en komplet kopi af et repository fra en server, hvilket giver en udvikler en lokal version at arbejde med.

## 10. Hvorfor bruger udviklere versionskontrol som Git?
Versionskontrol gør det muligt at arbejde struktureret, spore fejl, eksperimentere med nye funktioner og samarbejde uden risiko for at miste arbejde eller lave fejl i projektet. Det er essentielt for teamwork og skalerbar udvikling.

## 11. Forklar om Developer Workflow med Git
Developer workflow involverer typisk følgende trin:
- Hent projektet (git clone).
- Lav en ny branch til en opgave (git checkout -b branch-navn).
- Lav ændringer og commits.
- Merge ændringer tilbage til Main gennem en pull request eller direkte merge.
- Gentag for hver opgave.

## 12. Visuelt billede af Master og flere branches
Forestil dig en linje, der repræsenterer Main eller Master, og på forskellige punkter forgrener andre linjer (branches) sig ud og møder Main igen, når de bliver merged tilbage. Dette danner et forgrenet mønster, hvor Main er den centrale linje, og hver branch repræsenterer en funktion, der til sidst flettes ind i projektets hovedgren.

![2024_10_29_08_49_55_Unavngiven_præsentation_Google_Slides_Google_Chrome](https://github.com/user-attachments/assets/182fe2e1-3ad7-4194-bf7a-c339c8780027)

# GitBash
Git Bash er et kommandolinjeværktøj, der giver en Unix-lignende kommandolinjeoplevelse på Windows. Det er primært designet til at give Windows-brugere adgang til Git-kommandolinjeværktøjer og -funktioner på samme måde som på Linux og macOS. Git Bash indeholder Bash-skal og et sæt af standard Unix-værktøjer, der giver en bekendt kommandolinjemiljø, som Git-brugere ofte arbejder med.

Med Git Bash kan du:
- Initialisere nye Git-repositories (git init).
- Staging, commit og push af ændringer (git add, git commit, git push).
- Navigere rundt i filstrukturen med kommandoer som cd, ls, pwd.
- Skrive og køre Bash-scripts, der kan automatisere opgaver.

## Opret projekt med Git Bash
Trin 1: Initialiser et nyt Git-projekt 
- Åbn Git Bash og naviger til den ønskede placering, hvor du vil oprette projektet. 
- I mit tilfælde: ' cd /c/Users/Rad/Desktop '
- Bekræft din placering: skriv ' pwd '. stien skulle i mit tilfælde vise /c/Users/Rad/Desktop

Trin 2: Opret en ny projektmappe 
- Opretter en ny mappe: ' mkdir mit-projekt '
- navigere ind i projektmappen: ' cd mit-projekt '

Trin 3: Initialiser et Git-repository
- Initialiser Git i mappen ved at skrive: ' git init '

Trin 4: Opret en Readme.txt fil 
- ' echo "Dette er mit test projekt" > Readme.txt ' 
- Bekræft at filen blev oprettet ved at liste filerne: ' ls ' 

Trin 5: Tilføj Readme.txt til staging-området 
- ' git add Readme.txt '
- Tjek status for at sikre at Readme.txt er i staging området: ' git status '
- Git kan muligvis advare dig om linjeterminering med en besked som LF will be replaced by CRLF. Dette er normalt, især på Windows, og kan ignoreres. Hvis du vil fjerne denne advarsel fremover, kan du bruge følgende kommando: ' git config --global core.autocrlf true '

Trin 6: Lav dit første commit (med en besked)
- ' git commit -m "Tilføj Readme.txt fil til projektet" ' 

## Hvad er en merge conflict? Hvordan løser man en merge conflict?
En merge conflict opstår, når du forsøger at flette to grene, og begge grene har ændringer i de samme linjer i en fil. Git kan derfor ikke automatisk vælge, hvilken ændring der skal beholdes. 

For at løse konflikten skal du åbne filen, vælge hvilken ændring du vil beholde (eller kombinere dem), gemme filen, tilføje den til staging med git add, og derefter lave et commit for at afslutte fletningen.

## Ekstra
- Projekt = Repository
- Working directory = Mappelokation på computeren, hvor Repository ligger
- Commit = Gem i git-databasen
- Staging = Før vi laver commit, forbereder vi og vælger, hvilke filer vi vil commit

