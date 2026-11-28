## Version 0.8

Cette version ajoute le coffre local facultatif chiffré, les phrases secrètes, l’import/export JSON des profils, un vérificateur de règles hors ligne, des raccourcis clavier et des tailles de fenêtre réglables.

### Confidentialité et sécurité

- Le coffre n’enregistre un résultat qu’après votre action explicite.
- Les entrées du coffre sont chiffrées localement en AES-256-GCM.
- La clé est dérivée de la phrase maîtresse, qui n’est pas enregistrée.
- Le coffre se verrouille après cinq minutes d’inactivité et à la fermeture de la fenêtre.
- La phrase maîtresse oubliée ne peut pas être récupérée.
- Les phrases secrètes et les contrôles de politique fonctionnent hors ligne.
- Les profils exportés ne contiennent que des réglages, jamais de mots de passe.

### Inclus

- EXE Windows x64 autonome
- MSIX Windows x64 destiné au Microsoft Store
- Historique complet des versions 0.1 à 0.8

L’EXE GitHub n’est pas signé par un certificat de signature de code. Windows peut afficher un avertissement SmartScreen avant son lancement.
