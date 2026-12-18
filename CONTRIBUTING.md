# Contributing / Contribuer

Thank you for considering a contribution to MapleSpike. This document is
the organisation default. A repository may add its own `CONTRIBUTING.md`
with project-specific setup; where the two differ, the repository version
governs for that repository.

Merci d'envisager une contribution à MapleSpike. Ce document est la valeur
par défaut de l'organisation. Un dépôt peut ajouter son propre
`CONTRIBUTING.md` avec l'installation propre au projet; en cas de
différence, la version du dépôt s'applique à ce dépôt.

## Before you start / Avant de commencer

- Check the repository status label (design, prototype, beta, stable) so
  your effort matches the project's stage.
- Search existing issues and pull requests before opening a new one.
- Open an issue before large or behaviour-changing work, so the approach
  can be agreed before code is written.
- For security issues, do not open a public issue. Follow `SECURITY.md`
  and write to security@maplespike.ca.

- Vérifiez l'étiquette d'état du dépôt (conception, prototype, bêta,
  stable) pour que votre effort corresponde à l'étape du projet.
- Cherchez dans les tickets et demandes de tirage existants avant d'en
  ouvrir un nouveau.
- Ouvrez un ticket avant un travail important ou qui change le
  comportement, pour convenir de l'approche avant d'écrire le code.
- Pour les problèmes de sécurité, n'ouvrez pas de ticket public. Suivez
  `SECURITY.md` et écrivez à security@maplespike.ca.

## Developer Certificate of Origin / Certificat d'origine du développeur

MapleSpike uses the Developer Certificate of Origin (DCO), version 1.1,
instead of a contributor licence agreement (CLA). There is no CLA to sign
and no copyright assignment. By signing off, you certify that you wrote the
contribution or otherwise have the right to submit it under the
repository's licence.

Add a sign-off line to each commit:

```text
Signed-off-by: Your Name <your.email@example.ca>
```

Git adds this for you with the `-s` flag:

```bash
git commit -s -m "Describe the change"
```

Use your real name and a reachable email address. Pseudonymous sign-offs
cannot be verified and may be asked to be redone. The full DCO text is at
<https://developercertificate.org/>.

MapleSpike utilise le certificat d'origine du développeur (DCO), version
1.1, plutôt qu'une entente de licence de contributeur (CLA). Il n'y a pas
de CLA à signer ni de cession de droits d'auteur. En signant, vous
certifiez que vous avez écrit la contribution ou que vous avez le droit de
la soumettre sous la licence du dépôt. Ajoutez la ligne `Signed-off-by` à
chaque commit, par exemple avec `git commit -s`. Utilisez votre vrai nom et
une adresse courriel joignable.

## Licence / Licence

Each repository carries its own `LICENSE` file. Contributions are accepted
under that repository's licence. If a repository has no `LICENSE` file,
ask in an issue before contributing code, because the terms are not yet
settled.

Chaque dépôt porte son propre fichier `LICENSE`. Les contributions sont
acceptées sous la licence de ce dépôt. Si un dépôt n'a pas de fichier
`LICENSE`, demandez dans un ticket avant de contribuer du code, car les
conditions ne sont pas encore établies.

## Making a change / Apporter un changement

1. Fork the repository, or branch if you have write access. Never push
   directly to the default branch.
2. Keep the change focused: one concern per pull request.
3. Match the existing style. The repository `.editorconfig` and formatters
   are the authority, not personal preference.
4. Add or update tests for behaviour you change, and run the test suite
   locally before pushing.
5. Update documentation in the same pull request, in English and French
   where the surface is bilingual.
6. Describe what changed, why, and how you tested it in the pull request
   template. Honest status language applies: do not describe a prototype
   as finished.

1. Bifurquez le dépôt, ou créez une branche si vous avez accès en écriture.
   Ne poussez jamais directement sur la branche par défaut.
2. Gardez le changement ciblé : un sujet par demande de tirage.
3. Suivez le style existant. Le fichier `.editorconfig` et les formateurs
   du dépôt font autorité.
4. Ajoutez ou mettez à jour les tests du comportement modifié, et lancez la
   suite de tests localement avant de pousser.
5. Mettez à jour la documentation dans la même demande, en anglais et en
   français lorsque la surface est bilingue.
6. Décrivez ce qui a changé, pourquoi, et comment vous l'avez testé.
   N'écrivez pas qu'un prototype est terminé.

## Language and writing / Langue et rédaction

- English text uses Canadian spelling (en-CA): behaviour, licence as a
  noun, organisation, centre.
- Public MapleSpike surfaces are bilingual: Canadian English and Canadian
  French. If you cannot write the French half, say so in the pull request
  and a reviewer will help; do not ship unreviewed machine translation as
  final text.
- No em dashes. Use commas, periods, colons, semicolons, or hyphens.
- Write plainly. Claims need evidence: measured, dated numbers or none.

- Le texte anglais utilise l'orthographe canadienne (en-CA).
- Les surfaces publiques de MapleSpike sont bilingues : anglais canadien et
  français canadien. Si vous ne pouvez pas écrire la moitié française,
  dites-le dans la demande et une personne réviseure aidera; ne publiez pas
  une traduction automatique non relue comme texte final.
- Pas de tirets cadratins. Utilisez des virgules, des points, des
  deux-points, des points-virgules ou des traits d'union.
- Écrivez simplement. Les affirmations exigent des preuves : des chiffres
  mesurés et datés, ou aucun chiffre.

## Privacy and data rules / Règles de vie privée et de données

- Never commit secrets, tokens, keys, or credentials, even revoked ones.
- Never commit personal data or production data. Test fixtures use
  synthetic data only.
- Prefer designs that collect less. If a change adds data collection, say
  what is collected, why, where it is stored, and how it is deleted, in
  the pull request description.
- Generalise and parameterise: no personal names, addresses, hostnames, or
  account identifiers hardcoded in shared code. Use configuration.

- Ne commettez jamais de secrets, jetons, clés ou identifiants, même
  révoqués.
- Ne commettez jamais de données personnelles ou de production. Les données
  de test sont synthétiques seulement.
- Préférez les conceptions qui recueillent moins. Si un changement ajoute
  une collecte, dites quoi, pourquoi, où c'est stocké et comment c'est
  supprimé, dans la description de la demande.
- Généralisez et paramétrez : aucun nom personnel, adresse, nom d'hôte ou
  identifiant de compte codé en dur dans le code partagé.

## AI-assisted contributions / Contributions assistées par IA

AI assistance is allowed. The human contributor remains accountable for
the change: you must understand it, test it, and be able to explain it in
review. Disclose substantial AI assistance in the pull request description,
and do not submit generated text, translations, or code you have not read.

L'assistance par IA est permise. La personne contributrice reste
responsable du changement : vous devez le comprendre, le tester et pouvoir
l'expliquer en révision. Déclarez une assistance substantielle par IA dans
la description de la demande, et ne soumettez pas de texte, de traduction
ou de code généré que vous n'avez pas lu.

## Review expectations / Attentes en révision

- Review is best effort. There is no promised review or response time.
- Maintainers may ask for smaller pull requests, more tests, or a design
  discussion first. That is normal, not a rejection of you.
- A change may be declined if it does not fit the project's scope or
  status. The reason should be stated plainly in the thread.

- La révision se fait au mieux des efforts. Aucun délai de révision ou de
  réponse n'est promis.
- Les personnes responsables peuvent demander des demandes plus petites,
  plus de tests ou une discussion de conception d'abord.
- Un changement peut être refusé s'il ne correspond pas à la portée ou à
  l'état du projet. La raison doit être dite clairement dans le fil.
