# LAB-17-Cracker-OWASP-Uncrackable-Android-Level-3
                     
                     Étape 1 : Démarrer l'émulateur Pixel 6
                     
<img width="299" height="431" alt="image" src="https://github.com/user-attachments/assets/aa5259b6-e6dc-4a5c-98de-9b7f7d86541c" />

<img width="218" height="351" alt="image" src="https://github.com/user-attachments/assets/9d85b153-dbcd-45ff-8dca-80d5fe6e8461" />

                      Étape 2 : Vérifier que l'émulateur est reconnu

  
<img width="851" height="334" alt="image" src="https://github.com/user-attachments/assets/d4c99b02-0a12-4d30-aca5-86b2563d1fbb" />

L'inconvénient de cette méthode est que vous devrez refaire cette navigation à chaque nouvelle fenêtre de terminal.

                             Étape 3 : Installer l'APK

  <img width="800" height="239" alt="image" src="https://github.com/user-attachments/assets/18d8c7d8-fdaa-4ba2-b95b-cade47ffcd62" />

                              Lancer l'application
                              
<img width="188" height="290" alt="Capture d&#39;écran 2026-05-20 194935" src="https://github.com/user-attachments/assets/4bb42435-3c64-412a-a2eb-dd0f357514f0" />

<img width="131" height="275" alt="image" src="https://github.com/user-attachments/assets/86e114a5-8f67-466b-b8db-c237b9f9c0f1" />

<img width="143" height="294" alt="image" src="https://github.com/user-attachments/assets/31962a86-532e-46fb-8b1a-de370e8c17f1" />

                             Le vrai secret

 <img width="122" height="268" alt="image" src="https://github.com/user-attachments/assets/113b3e16-70cc-4e70-8ab9-81f76ceb80e7" />

 <img width="129" height="271" alt="image" src="https://github.com/user-attachments/assets/ec0aa72d-66ce-4c1f-bf9a-a478a1f2e86f" />

                           Étape 2 (rappel) : Décompiler l'APK
                           
  -> apres Téléchargements de file APKTOOLS.bat   :
  on  Vérifier l'extension réelle et on Renommer le fichier
  
  <img width="683" height="413" alt="image" src="https://github.com/user-attachments/assets/47428f0b-165c-44b2-bfbd-efd882d32cad" />

-> Ensuite, copie les deux fichiers et  Ajouter au PATH  :

  <img width="902" height="83" alt="image" src="https://github.com/user-attachments/assets/c5f30edf-bf86-4d73-aef0-7184ae14d8f0" />

-> ester apktool :

 <img width="764" height="497" alt="image" src="https://github.com/user-attachments/assets/b398441b-c20c-4d67-ac77-1bf885875b87" />

->  pour décompiler l'APK :

<img width="950" height="212" alt="image" src="https://github.com/user-attachments/assets/503e6aab-882f-422a-824c-cf7ca982c34d" />

-> on Vérifie que le dossier a bien été créé

<img width="784" height="410" alt="image" src="https://github.com/user-attachments/assets/6e4721e1-d821-4bc0-b8a8-260fc7618a3f" />

                        
                         Étape 3 : Patch smali – Supprimer le message "tampered" / root
-> on Lance VS Code : 

<img width="767" height="47" alt="image" src="https://github.com/user-attachments/assets/63fa4e5e-0f90-4449-a164-ed5fa675aef7" />

<img width="959" height="496" alt="image" src="https://github.com/user-attachments/assets/9dcbe048-d5f5-4e4b-8380-b4e107acaf48" />

-> le bloc d'erreur : 

<img width="591" height="258" alt="image" src="https://github.com/user-attachments/assets/2664e13f-8dd1-42e8-898b-139fc82e6f49" />

-> Effectuer le patch :

<img width="414" height="65" alt="image" src="https://github.com/user-attachments/assets/999ce2ea-cfb2-44b4-aa03-9fc2616b7cbf" />

                       Recompiler l'APK patché
-> Recompiler

<img width="945" height="191" alt="image" src="https://github.com/user-attachments/assets/597920b6-dffc-40bb-a6c3-23d068e9b859" />

-> Générer une clé debug et Signer l'APK avec jarsigner :

<img width="959" height="455" alt="image" src="https://github.com/user-attachments/assets/8582fae1-e59a-44ca-99df-fface79f4d04" />

<img width="920" height="458" alt="image" src="https://github.com/user-attachments/assets/3e4b6fbe-34b1-488c-b601-16a295f2941d" />

-> Installer la version signée

<img width="838" height="50" alt="image" src="https://github.com/user-attachments/assets/a84b6ee1-11e7-4d48-898e-300b7e6b82e9" />

                    Recompiler avec apktool et signer automatiquement

<img width="947" height="499" alt="image" src="https://github.com/user-attachments/assets/aee1c92d-e5f6-448d-9fd0-4242eeaba313" />

                    Étape 4 : Installer l'APK patché et signé
                    
<img width="873" height="88" alt="image" src="https://github.com/user-attachments/assets/2b7f6509-7f74-4542-8e5f-bc79dfe6d908" />

                   
                   
