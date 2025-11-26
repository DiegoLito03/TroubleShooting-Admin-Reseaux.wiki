# < Titre du travail >

- Auteur(s) : Diego
- Date : 26-11-25
- Usage des IAGs : 

Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème, ...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).  


## 1. Bug Report

Probleme sur reseau local d'entreprise, lorse qu'on essaye de ping www.google.com on tombe sur un message d'erreur:

<img width="720" height="91" alt="googleee" src="https://github.com/user-attachments/assets/7f853599-0168-45cd-b906-154347696984" />

 
## 2. Collecte des symptômes

Je fais un ping 8.8.8.8 pour verifier une fausse connectivité internet visible sur la trame Wireshark puis je fais un ping google pour voir directement les erreurs dans la trame.

<img width="991" height="270" alt="wireshark" src="https://github.com/user-attachments/assets/69892334-5530-429d-bcd9-95ef3ef78be7" />


Après la description du bug vient la phase d'enquête.  Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré.  Pour cela, à vous d'utiliser les bons outils ! 

Dans ce rapport, pour chaque outil utilisé : 

- Nommez-le
- Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
- Indiquez quel serait le résultat que vous obtiendriez en situation normale (= _output attendu_)
- Donnez l'_output obtenu_ (screenshot ou output textuel selon les circonstances)
- Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse) 

### Liste des outils :

- Wireshark,
- netstat,


Selon les cas, vous pourriez aussi utiliser : 
- ping, 
- traceroute, 
- ip a, 
- dig/nslookup, 
- affichage de fichiers systèmes, 
- nmap, ... 

Note : Au stade actuel, vous **ne devez toujours pas** aller **examiner les fichiers de configuration**. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.  

## 3. Identification et description du problème 

Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.  

1. Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.  


Exemple fictif et non technique :  
   * Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.   
   * J'investigue et récolte un indice : mon fils a du chocolat sur le visage
   * Hypothèse : mon fils a mangé le chocolat.  
Ici, le lien entre l'indice observé et l'hypothèse est assez évident. 


2. Votre hypothèse devrait vous indiquer une erreur probable dans les configurations.  Allez à présent vérifier dans les fichiers de configuration si elle est correcte.  

## 4. Proposition de solution 
Une fois le problème identifié, il faut le corriger.  

- Expliquez les changements effectués pour rétablir l'état attendu du système. 
- Validez votre résolution :
  * donnez les commandes à utiliser pour prouver que le bug est résolu. 
  * montrer une preuve (screenshot) que c'est bien le cas

