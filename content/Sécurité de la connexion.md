# Sécurité de la connexion

## 2026-12-02 — Le mot de passe n'apparaît plus jamais dans l'adresse
*Fusionné dans develop et dans main*

**Avant :** Si l'on validait le formulaire de connexion avant que la page ait fini de se charger, l'adresse e-mail et le mot de passe s'affichaient dans la barre d'adresse du navigateur, et pouvaient rester dans l'historique ou les journaux du serveur. Le même risque existait pour l'inscription, le mot de passe oublié, le changement de mot de passe ou d'adresse, la suppression du compte et la double authentification.

**Maintenant :** Tous ces formulaires envoient leurs informations de façon invisible, même quand la page n'est pas encore chargée. Dans ce cas, l'utilisateur revoit simplement le formulaire et doit le remplir à nouveau ; rien n'est exposé.

