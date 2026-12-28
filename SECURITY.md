# Politique de sécurité

*English version below.*

## Signaler une vulnérabilité

**N'ouvrez pas de ticket public** pour une vulnérabilité. Deux voies privées, en français ou en anglais :

1. **De préférence**, le signalement privé de GitHub : onglet **Security** du dépôt concerné, puis **Report a vulnerability**. En cas de doute sur le dépôt, le [formulaire général](https://github.com/Cloison-OS/.github/security/advisories/new) convient ;
2. sinon, un courriel à [security@cloison-os.fr](mailto:security@cloison-os.fr).

Indiquez si possible le dépôt et le commit ou la version, les étapes pour reproduire, et l'effet constaté. Un signalement incomplet vaut mieux qu'un signalement tardif.

## Ce que vous pouvez attendre

- Un accusé de réception sous 14 jours au plus, le plus souvent bien avant.
- Une réponse sur le fond : problème confirmé, écarté avec la raison, ou questions complémentaires.
- Une date de publication convenue avec vous, puis un avis de sécurité GitHub qui vous cite, si vous le souhaitez.

Le projet est tenu par une seule personne : il ne promet pas de délai de correction et n'offre pas de récompense.

## Périmètre

- **Concerné** : le code et la configuration des dépôts de l'organisation Cloison-OS, dont nos correctifs apportés à des logiciels tiers, et le site cloison-os.fr.
- **À signaler au projet d'origine** : une faille de FreeBSD, strongSwan, OpenSSL, Wintun ou d'un autre composant non modifié. En cas de doute, écrivez-nous.
- Les limites déjà décrites dans un README ou un ticket ne sont pas des vulnérabilités nouvelles.

N'essayez que vos propres installations, jamais les systèmes ni les données d'autrui.

## Versions

CloisonOS est en développement : aucune image n'est publiée. Le client Windows n'existe qu'en pré-versions d'essai, à ne pas utiliser en production, et sa publication est suspendue.

---

# Security policy

## Reporting a vulnerability

**Please do not open a public issue** for a vulnerability. Use one of these private channels, in English or French:

1. **preferably**, GitHub private reporting: **Security** tab of the affected repository, then **Report a vulnerability**. If you are not sure which repository, use the [general form](https://github.com/Cloison-OS/.github/security/advisories/new);
2. otherwise, email [security@cloison-os.fr](mailto:security@cloison-os.fr).

If you can, include the repository and commit or version, steps to reproduce, and the observed impact. An incomplete report is better than a late one.

## What to expect

- An acknowledgement within 14 days at most, usually much sooner.
- An answer on substance: confirmed, declined with the reason, or further questions.
- A publication date agreed with you, then a GitHub security advisory crediting you if you wish.

The project is maintained by one person: it does not promise a time to fix and offers no bounty.

## Scope

- **In scope**: code and configuration in the Cloison-OS repositories, including our patches to third-party software, and the cloison-os.fr website.
- **Report upstream**: flaws in unmodified FreeBSD, strongSwan, OpenSSL, Wintun or other components. When in doubt, contact us.
- Limitations already described in a README or an issue are not new vulnerabilities.

Only test your own installations, never other people's systems or data.

## Versions

CloisonOS is under development: no image has been released. The Windows client exists only as test pre-releases, not for production use, and its publication is on hold.
