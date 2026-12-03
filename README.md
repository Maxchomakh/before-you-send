# before-you-send

**FR** · [EN below](#english)

Une compétence (skill) pour Claude qui vérifie un site, un contrat de jeton, un compte social ou un message **avant** d'envoyer de l'argent. Elle rend un niveau de risque (FAIBLE / MOYEN / ÉLEVÉ / INCONNU) avec les preuves et leurs sources.

## Ce que ça vérifie
- **Site** : âge du domaine, HTTPS, ressemblance avec une marque connue, gains « garantis », fausse urgence, équipe anonyme, liens vers d'autres domaines.
- **Jeton** : code vérifié sur l'explorateur, nombre de détenteurs, pouvoir du propriétaire (créer des jetons, bloquer des transferts), adresse identique à celle du site officiel.
- **Compte social** : âge, usurpation de nom ou de logo, offres de « récupération de fonds ».
- **Message** : adresse reçue en privé ou en groupe, demande de phrase secrète ou de clé, pression pour agir vite.

## Utilisation
Ajoute le contenu de `skills/before-you-send/SKILL.md` comme compétence dans ton Claude (selon ton compte et tes réglages, cette option peut ne pas être disponible), puis colle un lien, une adresse ou un message et demande : « est-ce fiable ? ».

## Limites honnêtes
- Aucun outil ne détecte toutes les arnaques. **« Risque faible » ne veut pas dire « sûr ».**
- Le résultat dépend de ce que Claude peut consulter sur le web à ce moment. Si une page est bloquée, il le dit.
- Il liste des **signaux d'alerte**, jamais un verdict, et n'accuse personne de fraude.
- Ce n'est pas un conseil financier.

## Ce que la compétence ne fait jamais
Demander ou manipuler une clé privée, une phrase secrète, un mot de passe ; connecter un portefeuille ; envoyer de l'argent ; publier quoi que ce soit.

Licence : MIT. Contributions et signalements bienvenus (voir `SECURITY.md`).

---

## English

A skill for Claude that checks a website, a token contract, a social account or a message **before** you send money. It returns a risk level (LOW / MEDIUM / HIGH / UNKNOWN) with evidence and sources.

### What it checks
- **Website**: domain age, HTTPS, brand look-alikes, "guaranteed" returns, fake urgency, anonymous team, links to other domains.
- **Token**: verified code on the block explorer, holder count, owner powers (mint, pause), address matches the official site.
- **Social account**: age, name/logo impersonation, "fund recovery" offers.
- **Message**: address received in a DM or group, requests for a seed phrase or key, pressure to act fast.

### Usage
Add the content of `skills/before-you-send/SKILL.md` as a skill in your Claude (availability depends on your account and settings), then paste a link, an address or a message and ask: "is this safe?".

### Honest limits
- No tool catches every scam. **"LOW risk" does not mean "safe".**
- Results depend on what Claude can reach on the web at the time. If a page is blocked, it says so.
- It lists **red flags**, never a verdict, and does not accuse anyone of fraud.
- Not financial advice.

### What the skill never does
Ask for or handle private keys, seed phrases or passwords; connect a wallet; send money; publish anything.

License: MIT. Contributions and reports welcome (see `SECURITY.md`).
