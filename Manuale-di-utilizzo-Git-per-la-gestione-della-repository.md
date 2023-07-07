# Manuale di utilizzo Git

## Creazione di una nuova feature

Per aggiungere una nuova funzionalità all'applicazione seguiamo questa procedura:

### Setup

Per prima cosa è necessario creare un nuovo branch in locale (a partire dal branch main) sul quale fare le modifiche:

1. spostarsi nel branch main: `git checkout main`
2. creare un nuovo branch locale: `git checkout -b nome_branch`

### Sviluppo

A questo punto è possibile procedere con le modifiche del codice, ripetere gli step di questa fase tutte le volte che è necessario.

1. effettuare le modifiche al codice
2. aggiungere le modifiche effettuate al branch locale: `git add .`
3. effettuare il commit delle modifiche aggiunte `git commit -m "messaggio"`  
	> è possibile riferirsi ad un issue inserendo all'interno del messaggio il carattere `#` seguito dal numero dell'issue al quale si vuole fare riferimento (es: git commit -m "messaggio #1")
	
4. effettuare il push nella repository remota  `git push`  
	4.1. Durante il primo push il branch non è ancora presente nella repository remota, per effettuare il push creando il branch remoto eseguire il seguente comando: `git push --set-upstream origin nome_branch`
	
### Pubblicazione

Quando lo sviluppo della nuova feature è stato completato è possibile unire (merge) il codice del nuovo branch con quello del branch main, per farlo seguire la seguente procedura:

1. creare una pull request  

**DA CONTINUARE..**

## Situazioni comuni

<b>Vorrei lavorare su un branch che è presente nella repository remota ma non in quella locale, come faccio a scaricarlo?</b>

Per farlo spostarsi nel branch main ed eseguire il comando `git pull`, questo comando scaricherà tutto il contenuto della repository remota aggiornandolo con quella locale.

<b>Stavo lavorando su un branch ed è stato effettuato il merge di un altro nel branch main, come faccio ad aggiungere le modifiche nel branch sul quale sto lavorando?</b>

Per farlo è necessario spostarsi nel branch nel quale si desiderano importare le modifiche presenti nel branch main ed eseguire il seguente comando:

