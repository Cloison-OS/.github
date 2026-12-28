# Contribuer à CloisonOS

*English summary below.*

CloisonOS est en développement et tenu par une seule personne. Les retours sont les bienvenus ; les réponses peuvent prendre du temps, et une proposition peut être refusée parce qu'elle s'écarte des décisions du projet.

**Une vulnérabilité ?** Pas de ticket public : suivez la [politique de sécurité](https://github.com/Cloison-OS/.github/blob/main/SECURITY.md).

## Tickets

- Cherchez d'abord un ticket existant, dans le dépôt concerné.
- Pour un défaut : version ou commit, étapes, résultat attendu, résultat obtenu.
- Retirez des journaux les secrets, les adresses et les noms internes.
- Français ou anglais.

## Demandes de fusion

1. **Ouvrez un ticket avant tout changement important.** Les choix d'architecture sont consignés dans les [décisions (ADR)](https://github.com/Cloison-OS/docs/blob/main/docs/decisions/README.md) ; un changement qui en contredit une commence par une discussion.
2. **Un seul sujet par demande**, de taille relisible. Pas de reformatage au passage.
3. **Essayez votre changement** et dites comment : commandes, système, résultat. La CI du dépôt, quand il en a une, doit passer.
4. **Vous répondez de ce que vous proposez** : vous avez relu chaque ligne, vous savez l'expliquer et vous en connaissez l'origine, quels que soient les outils employés.
5. **Aucune nouvelle dépendance** sans accord préalable dans un ticket.
6. Une route de l'API ajoutée ou modifiée l'est d'abord dans le [référentiel des routes](https://github.com/Cloison-OS/docs/blob/main/docs/architecture/api-routes.md).

Documentation, commentaires et messages de commit sont en français, les identifiants du code en anglais. Si vous n'écrivez pas le français, proposez en anglais : nous adapterons.

## Commits

- Commits **signés** (GPG, SSH ou S/MIME), avec une clé connue de GitHub : la branche `main` de chaque dépôt n'accepte que des commits vérifiés, et un commit non signé peut bloquer la fusion.
- Ligne `Signed-off-by:` dans chaque commit d'une contribution externe (`git commit -s`), par laquelle vous certifiez le [Developer Certificate of Origin 1.1](https://developercertificate.org/). Elle est vérifiée à la relecture. Le nom et l'adresse indiqués restent publics ; l'adresse `noreply` de GitHub convient.

## Licence des contributions

Votre contribution est placée sous la licence du dépôt, [BSD-2-Clause](https://opensource.org/license/bsd-2-clause), et vous en gardez les droits d'auteur. Aucun accord de cession n'est demandé.

Exception : les correctifs apportés à un logiciel tiers suivent la licence de ce logiciel, par exemple la GPL version 2 ou ultérieure pour strongSwan.

---

# Contributing to CloisonOS (summary)

CloisonOS is under development and maintained by one person. Feedback is welcome; replies may take time.

- **Vulnerabilities**: never in a public issue, see the [security policy](https://github.com/Cloison-OS/.github/blob/main/SECURITY.md).
- **Issues and pull requests** are accepted in English or French. Open an issue before any significant change: design decisions are recorded as [ADRs](https://github.com/Cloison-OS/docs/blob/main/docs/decisions/README.md) (in French).
- **Pull requests**: one topic each, tested, no new dependency without prior agreement. You are accountable for what you submit: you have reviewed every line, can explain it and know where it comes from, whatever tools you used.
- **Commits** must be signed with a key known to GitHub (`main` only accepts verified commits) and carry a `Signed-off-by:` line certifying the [DCO 1.1](https://developercertificate.org/), checked during review.
- **Licence**: contributions are under the repository's licence (BSD-2-Clause) and you keep your copyright. Patches to third-party software follow that software's licence.
