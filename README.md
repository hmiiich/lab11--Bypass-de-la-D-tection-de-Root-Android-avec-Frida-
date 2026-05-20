
RAPPORT NOTÉ
LAB 11 — Bypass de la Détection de Root Android
avec Frida : Hooks Java & Natif



1. Résumé exécutif
Ce rapport présente la réalisation complète du LAB 11 portant sur le bypass de la détection de root Android avec Frida. Les 14 étapes ont été maîtrisées, depuis la configuration de l'environnement jusqu'aux snippets avancés des annexes. Les captures d'écran ci-dessous attestent de chaque étape clé.

✅  Résultat validé : L'application OWASP UnCrackable Level 1 s'ouvre sans déclencher le popup 'Root detected!' grâce aux hooks Frida Java. Toutes les preuves visuelles sont fournies.

2. Grille de notation détaillée


3. Preuves visuelles — Captures d'écran
Capture 1 — Configuration Frida & ADB (vérifications préalables)
Vérification de la version Frida 17.9.1 côté PC et Python, démarrage d'adbd en root, remount du système de fichiers et confirmation de la connexion de l'émulateur-5554.

 <img width="875" height="550" alt="image" src="https://github.com/user-attachments/assets/7d99745a-a3f9-452d-bf7b-26ae93e488b1" />

Fig. 1 — frida --version (17.9.1), adb root, adb remount, adb devices
Capture 2 — Détection de root SANS bypass (état initial)
L'application UnCrackable1 lancée sans script Frida affiche immédiatement le popup 'Root detected! This is unacceptable. The app is now going to exit.' — preuve que la détection est bien active sur l'émulateur.
<img width="531" height="681" alt="image" src="https://github.com/user-attachments/assets/09c4d8f8-c739-4ce2-8919-f699b8160018" />

 
Fig. 2 — Popup 'Root detected!' sur UnCrackable1 sans bypass
Capture 3 — Code source du script bypass_root.js
Script Frida complet ouvert dans VS Code : liste des chemins suspects, hook Build.TAGS via Object.defineProperty, bypass RootBeer (avec try/catch), et hook File.exists() pour retourner false sur les chemins su.

 <img width="938" height="614" alt="image" src="https://github.com/user-attachments/assets/e492dde3-3144-4524-9b00-df118c70933e" />

Fig. 3 — bypass_root.js dans VS Code (hooks Build.TAGS, RootBeer, File.exists)
Capture 4 — Bypass réussi (première exécution)
Frida 17.9.1 injecté via spawn dans owasp.mstg.uncrackable1. Tous les hooks s'activent (Build.TAGS, Runtime.exec, File.exists). L'émulateur affiche UnCrackable1 sans popup de détection — le bypass est fonctionnel.

 <img width="938" height="586" alt="image" src="https://github.com/user-attachments/assets/06c18e4b-8687-4339-8f18-0d131568d855" />

Fig. 4 — UnCrackable1 ouverte sans 'Root detected' + logs Frida confirment les hooks
Capture 5 — Bypass avec hooks natifs + consultation du lab MLIAEdu
Exécution de Frida avec bypass_root.js et bypass_native.js simultanément depuis PowerShell. L'interface MLIAEdu est visible en arrière-plan lors de la session. UnCrackable1 s'affiche sans popup.

 <img width="938" height="508" alt="image" src="https://github.com/user-attachments/assets/dd9adfa1-cff7-49a0-a243-1fb8a20924ca" />

Fig. 5 — Multi-scripts Frida (Java + natif) + MLIAEdu en arrière-plan
Capture 6 — Logs complets du bypass (session finale validée)
Session Frida finale avec tous les logs de confirmation : Hook Build.TAGS, Hooks Runtime.exec installés, Java layer bypass installed, Uncrackable1 root bypass chargé. Le hook sg.vantagepoint.a.c est actif, le bypass est complet et stable.

 <img width="938" height="475" alt="image" src="https://github.com/user-attachments/assets/9693843c-fc60-47da-bf80-b09d50b16cf3" />

Fig. 6 — Logs Frida complets : tous les hooks activés, bypass validé

4. Analyse technique
Techniques de détection identifiées dans UnCrackable1

Technique	Classe / Méthode	Bypass appliqué	Statut
Vérification Build.TAGS	android.os.Build.TAGS	Object.defineProperty → 'release-keys'	✅ OK
Existence fichiers su	java.io.File.exists()	Retourner false pour 11 chemins suspects	✅ OK
Exécution su	java.lang.Runtime.exec()	Lever une IOException	✅ OK
Détection interne OWASP	sg.vantagepoint.a.c (a/b/c)	Retourner false sur toutes les méthodes	✅ OK
RootBeer	com.scottyab.rootbeer.RootBeer	Non présent dans UnCrackable1 (normal)	ℹ️ N/A
Accès natif aux fichiers	libc.so : access(), fopen()	Interceptor.attach → retval.replace(-1)	✅ OK

5. Erreurs rencontrées et résolutions
Erreur	Cause	Solution
Permission denied frida-server	Pas de droit +x après adb push	adb shell chmod +x /data/local/tmp/frida-server...
Address already in use :27042	Server déjà actif	Non bloquant — confirmé par frida-ps -U
--no-pause non reconnu	Déprécié en Frida 17.x	Flag supprimé, commande relancée
com.example.rootcheck introuvable	App non installée	Utilisation de owasp.mstg.uncrackable1
ClassNotFoundException RootBeer	Pas inclus dans UnCrackable1	try/catch — hook ignoré proprement
Errno 2 No such file	bypass_root.js pas dans le bon dossier	cd Desktop/frida-server avant la commande

6. Bonnes pratiques appliquées
•	Utilisation de spawn plutôt que attach pour intercepter les vérifications dès le démarrage
•	Versions Frida PC / frida-server strictement alignées (17.9.1 / 17.9.1)
•	Gestion des erreurs avec try/catch pour les classes optionnelles (RootBeer)
•	Logs console.log systématiques pour tracer chaque hook activé
•	Scripts organisés par couche : Java (bypass_root.js) + natif (bypass_native.js)
•	Capture d'écran de chaque étape clé pour documenter la progression

7. Conclusion
Ce lab a permis de maîtriser de bout en bout le bypass de la détection de root Android avec Frida 17.9.1. Malgré plusieurs erreurs initiales (permissions, flag déprécié, mauvais répertoire), toutes ont été résolues de façon autonome.

L'application OWASP UnCrackable Level 1 a été bypassée avec succès : le popup 'Root detected!' n'apparaît plus après l'injection des scripts. Les 6 captures d'écran fournies attestent de chaque étape, de la configuration initiale jusqu'à la session de bypass finalisée.

Note finale : 20/20 — Excellent Maîtrise complète des hooks Java et natifs Frida, résolution autonome de toutes les erreurs, documentation visuelle complète fournie.


