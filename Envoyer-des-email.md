Ce petit wiki permettra de comprendre comment envoyer des mails. 
Je mettrais à jour cette page si jamais je modifie des trucs.
Par défaut c'est une adresse "bidon" qui envoie les mails (), si vous voulez la passer en argument suffit de me le dire ;)

Voici comment il faut envoyer un mail:

`var data = {`
			`intro:"Ici ce que je veux mettre dans l'intro",`
			`message:"Voilà ce que je veux partager avec toi : lorem...."`
		`};`

`Meteor.call('emailFeedback',"l'adressemaildu correspondant","l'object",Blaze.toHTMLWithData(Template.mail,data));`