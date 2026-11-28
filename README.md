# Générateur de mot de passe complet gratuit

**Version 0.8 · Windows 10/11 · Gratuit · Français et English**

Créez des mots de passe précis ou des phrases secrètes, vérifiez vos propres règles et, si vous le choisissez, enregistrez des identifiants dans un coffre chiffré conservé sur votre PC.

## Captures d’écran

Les aperçus ci-dessous montrent l’interface et le détail de l’estimation de force de la version 0.7.

![Détail de l’estimation de force en français](images/Store-Capture-07-FR-Force.png)

![Strength estimate details in English](images/Store-Capture-07-EN-Force.png)

## Nouveautés de la version 0.8

- **Coffre local facultatif :** les mots de passe ne sont conservés que si vous choisissez explicitement de les enregistrer. Le site et le nom d’utilisateur sont facultatifs.
- **Chiffrement du coffre :** fichier local chiffré en AES-256-GCM, clé dérivée de la phrase maîtresse. Le coffre se verrouille après cinq minutes d’inactivité et à la fermeture de sa fenêtre. La phrase maîtresse n’est pas enregistrée et ne peut pas être récupérée.
- **Phrases secrètes :** composez une phrase mémorisable à partir de mots générés hors ligne, avec le nombre de mots et le séparateur de votre choix.
- **Contrôle de politique hors ligne :** définissez une longueur minimale et maximale, des catégories obligatoires et des caractères interdits. Aucun service de détection de mots de passe compromis n’est interrogé.
- **Profils importables/exportables :** transférez vos réglages par fichier JSON. Les mots de passe ne sont jamais inclus dans ces fichiers.
- **Accessibilité et fenêtre :** raccourcis clavier, contrôles mieux nommés pour les lecteurs d’écran et choix de taille de fenêtre.

## Fonctionnalités

- Longueur et répartition des minuscules, majuscules, chiffres et symboles réglables.
- Catégories activables ou désactivables et caractères personnalisés à éviter.
- Profils rapides et jusqu’à 20 profils personnalisés.
- Lots de mots de passe sans doublon, navigation et copie.
- Estimation théorique de force avec détails sur les catégories et les exclusions.
- Effacement temporisé du presse-papiers, avec compte à rebours.
- Français et anglais, thèmes clair et sombre.
- Génération hors ligne par générateur cryptographique.

### Raccourcis

- F5 ou Ctrl+G : générer un mot de passe.
- Ctrl+P : créer une phrase secrète.
- Ctrl+R : ouvrir le vérificateur de politique.
- Ctrl+S : ouvrir le coffre local.
- Ctrl+Maj+C : copier tout le lot.

## Télécharger

Téléchargez **GenerateurMotDePasseCompletGratuit_0.8.exe** depuis la [dernière version publiée sur GitHub](https://github.com/loictinant/Generateur-mot-de-passe-complet-gratuit/releases/latest). L’application autonome inclut son environnement d’exécution Windows. Le fichier EXE n’est pas signé par un certificat de signature de code; Windows peut afficher un avertissement SmartScreen.

L’application packagée pour le Microsoft Store est disponible depuis sa [fiche Microsoft Store](https://apps.microsoft.com/detail/9p7dgl8k9zgv?hl=fr-FR&gl=FR), après validation de la soumission.

Consultez l’[historique complet des versions 0.1 à 0.8](HISTORIQUE-MISES-A-JOUR-0.1-A-0.8.txt) et la [politique de confidentialité](POLITIQUE-CONFIDENTIALITE-0.8.txt).

## Confidentialité

La génération et le contrôle de règles s’effectuent localement. Aucun compte n’est requis et aucun mot de passe n’est envoyé à l’éditeur. Le coffre est facultatif : les entrées ne sont enregistrées que sur demande, dans un fichier local chiffré. L’éditeur ne détient pas la phrase maîtresse et ne peut pas récupérer les entrées si elle est perdue. Les profils exportés contiennent seulement les réglages.

Le presse-papiers Windows peut conserver une copie selon ses propres réglages, y compris son historique ou sa synchronisation.

## Informations

- **Éditeur :** TINANT LOIC
- **Version :** 0.8
- **Système :** Windows 10 (version 19041 ou ultérieure) et Windows 11, x64
- **Prix :** gratuit

[Site internet](https://loic-apps.duckdns.org/) · [GitHub](https://github.com/loictinant/Generateur-mot-de-passe-complet-gratuit) · [Microsoft Store](https://apps.microsoft.com/detail/9p7dgl8k9zgv?hl=fr-FR&gl=FR) · [Faire un don](https://www.paypal.me/loic008)
