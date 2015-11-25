Ce petit wiki permettra de comprendre comment envoyer des mails. 
Je mettrais à jour cette page si jamais je modifie des trucs.

Par défaut c'est une adresse "bidon" qui envoie les mails (ingi2255groupf@asmae.com), si vous voulez la changer et la passer en argument suffit de me le dire ;)

Voici comment il faut envoyer un mail:

[EDIT  25/11] il faut un userID pour envoyer les mails. Depuis le client : Meteor.userId()


`var data = {`

                        intro:"Bonjour Joseph !",

			important:"lorem1",

			texte:"lorem 2",

			encadre:"final2"

   `};`


`Meteor.call('emailFeedback',"l'adressemaildu correspondant","l'object",data,nid);`