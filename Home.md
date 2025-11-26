# < Titre du travail >

- Auteur(s) : _**Diego Ducamp**_
- Date : **26-11-25**

Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème, ...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).  


_## 1. Bug Report_

Probleme sur reseau local d'entreprise, lorse qu'on essaye de ping www.google.com on tombe sur un message d'erreur:

<img width="720" height="91" alt="googleee" src="https://github.com/user-attachments/assets/7f853599-0168-45cd-b906-154347696984" />

 
_## 2. Collecte des symptômes_

Depuis le pc Direction je fais un ping 8.8.8.8 pour verifier une fausse connectivité internet visible sur la trame Wireshark puis je fais un ping google pour voir directement les erreurs dans la trame. Je recois un refus du google et je regarde l'adresse du pc Direction : 192.168.0.12

<img width="991" height="270" alt="wireshark" src="https://github.com/user-attachments/assets/69892334-5530-429d-bcd9-95ef3ef78be7" />

### Liste des outils :

- Wireshark,
- netstat,
- named -g, 
- ping, 
- traceroute


_## 3. Identification et description du problème _

Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.  

1. Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.  


Exemple fictif et non technique :  
   * Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.   
   * J'investigue et récolte un indice : mon fils a du chocolat sur le visage
   * Hypothèse : mon fils a mangé le chocolat.  
Ici, le lien entre l'indice observé et l'hypothèse est assez évident. 


2. Votre hypothèse devrait vous indiquer une erreur probable dans les configurations.  Allez à présent vérifier dans les fichiers de configuration si elle est correcte.  

_## 4. Proposition de solution _
Une fois le problème identifié, il faut le corriger.  

- Expliquez les changements effectués pour rétablir l'état attendu du système. 
- Validez votre résolution :
  * donnez les commandes à utiliser pour prouver que le bug est résolu. 
  * montrer une preuve (screenshot) que c'est bien le cas

