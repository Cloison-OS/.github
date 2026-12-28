# CloisonOS

**No need for a plan B.**

CloisonOS est une distribution routeur/firewall dérivée de **FreeBSD**, durcie pour une cible **SecNumCloud** et le guide **ANSSI BP-028 niveau E** :

- **API First** : tout passe par l'API (CLI `cloison`, provider OpenTofu, Ansible), jamais par édition manuelle de fichiers ;
- **durcissement compilé** : ce qui n'est pas compilé ne peut pas être activé ;
- **déployée as-code** : image immuable, initialisation compatible cloud-init, secrets tirés d'OpenBao ;
- **cloisonnement natif** : isolation multi-tenant par Enclaves (VNET jails) et Perimeters (FIB).

Stack : FreeBSD, ZFS, pf, BIRD2, strongSwan (IKEv2 uniquement).

> **En développement** : aucune image n'est encore publiée.
>
> [Contribuer](https://github.com/Cloison-OS/.github/blob/main/CONTRIBUTING.md) · [Signaler une vulnérabilité / Report a vulnerability](https://github.com/Cloison-OS/.github/blob/main/SECURITY.md)
