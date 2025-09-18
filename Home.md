# Formation Outils IA : Utiliser l'IA Efficacement en Développement

---

## Slide 1 : Outils IA - Reconnaissance de Motifs Puissante, Pas de Boules de Cristal 🧠

### Ce que l'IA Fait Réellement
- **Reconnaissance de Motifs** : L'IA a vu des millions d'exemples de code et reconnaît des problèmes similaires
- **Prédiction Statistique** : Comme l'autocomplétion sous stéroïdes - prédit quelle solution fonctionne généralement
- **Synthèse de Connaissances** : Combine les motifs de ses données d'entraînement pour suggérer des approches

### Ce que l'IA Ne Peut Pas Faire
- **Connaître Votre Environnement Spécifique** : Ne connaît pas votre version CKAN, configuration serveur, ou structure de données
- **Comprendre le Contexte** : Ne peut pas voir votre base de code complète, déploiement, ou exigences métier
- **Garantir la Précision** : Fait des suppositions éduquées basées sur des motifs, pas des solutions définitives
- **Prendre la Responsabilité** : Vous possédez le code qui va en production

### 💡 **Idée Clé** : L'IA est comme un consultant très expérimenté qui a vu des tonnes de problèmes similaires mais n'a jamais travaillé dans votre entreprise.

---

## Slide 2 : Le Framework de Collaboration IA en 5 Étapes

### 🎯 1. Donner un Contexte Riche
- Détails du projet, versions, environnement
- Ce que vous avez déjà essayé
- Messages d'erreur spécifiques et symptômes

### 🔍 2. Être Précis
- Versions exactes (CKAN 2.9.7, Python 3.8)
- Détails de l'environnement (Docker, Ubuntu, etc.)
- Formats de fichiers, tailles de données, permissions utilisateur

### 📚 3. Demander Sources & Références
- "Pouvez-vous me diriger vers la documentation pour ceci ?"
- "Quelles ressources officielles supportent cette approche ?"
- Demander des liens pour vérifier l'information

### ⚠️ 4. Explorer Risques & Effets Secondaires
- "Qu'est-ce qui pourrait mal se passer avec cette approche ?"
- "Quels fichiers ou configurations ceci pourrait-il affecter ?"
- "Y a-t-il des problèmes de compatibilité à considérer ?"

### 🧪 5. Demander une Stratégie de Test
- "Comment puis-je tester ceci en sécurité ?"
- "Que dois-je sauvegarder avant d'essayer ceci ?"
- "Comment valider que cela a fonctionné correctement ?"

---

## Slide 3 : Prendre le Contrôle - Du Correctif Rapide à l'Investigation Appropriée

### 🚨 Le Problème
> "J'ai une erreur 403 avec xloader_hook, comment corriger ?"

### 🤖 **Réponse Typique Initiale de l'IA**
> "C'est généralement un problème de permissions. Essayez de lancer : `ckan config-tool webassets` pour reconstruire les assets et vérifiez vos permissions API. Redémarrez aussi vos services CKAN."

### ⚠️ **STOP ! Appliquez le Framework en 5 Étapes**

**🎯 Étape 1 - Demander du Contexte :**
> "Attendez, je dois vous donner plus de contexte. J'utilise CKAN 2.9.7 avec ckanext-xloader 0.12.2 sur Ubuntu 20.04. L'erreur '403 /api/3/action/xloader_hook' apparaît après le téléchargement CSV. Les tables se peuplent correctement mais les ressources restent en état 'datastore pending'. Quelles informations spécifiques avez-vous besoin sur ma configuration ?"

**🔍 Étape 2 - Obtenir de la Précision :**
> "Avant d'essayer webassets, que fait exactement cette commande ? Avec quelles versions cette solution est-elle testée ? Y a-t-il des considérations spécifiques à l'environnement ?"

**📚 Étape 3 - Demander des Sources :**
> "Pouvez-vous me diriger vers la documentation officielle CKAN qui couvre cette erreur 403 xloader_hook spécifique ? Où puis-je vérifier cette solution ?"

**⚠️ Étape 4 - Explorer les Risques :**
> "Qu'est-ce qui pourrait mal se passer si je lance cette commande webassets ? Quels fichiers pourrait-elle affecter ? Cela pourrait-il impacter d'autres parties de mon installation CKAN ?"

**🧪 Étape 5 - Demander une Stratégie de Test :**
> "Comment puis-je tester ceci en sécurité ? Que dois-je sauvegarder d'abord ? Comment valider que cela a fonctionné sans rien casser d'autre ?"

### 💡 **Résultat : Meilleure Compréhension, Implémentation Plus Sûre**
**Vous avez maintenant une conversation, pas juste suivre des instructions !**

---

## Rappelez-vous : L'IA est un Assistant Puissant, Vous êtes l'Ingénieur

**🎯 Utilisez l'IA pour accélérer votre travail, pas remplacer votre jugement**