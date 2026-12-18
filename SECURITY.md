# Security Policy / Politique de sécurité

## Reporting a vulnerability / Signaler une vulnérabilité

Report security vulnerabilities privately by email to
**security@maplespike.ca**.

Do not open a public issue, pull request, or discussion for a
vulnerability, and do not post exploit details publicly before maintainers
have had a reasonable chance to respond and a fix or mitigation is
available.

Where a repository has GitHub private vulnerability reporting enabled,
that route is also acceptable and reaches the same maintainers.

Signalez les vulnérabilités de sécurité en privé par courriel à
**security@maplespike.ca**.

N'ouvrez pas de ticket, de demande de tirage ou de discussion public pour
une vulnérabilité, et ne publiez pas de détails d'exploitation avant que
les personnes responsables aient eu une chance raisonnable de répondre et
qu'un correctif ou une atténuation soit disponible.

Lorsqu'un dépôt a activé le signalement privé de vulnérabilités de GitHub,
cette voie est aussi acceptable et rejoint les mêmes personnes
responsables.

## What to include / Quoi inclure

- The repository and component affected, and the version or commit you
  tested.
- A description of the issue and its impact, in plain language.
- Steps to reproduce, ideally minimal, using synthetic data only.
- Whether you believe the issue is already being exploited, and why.
- How you would like to be credited, or a clear statement that you prefer
  not to be named.

Please do not include real personal data, real credentials, or production
data in a report. If reproducing the issue seems to require them, describe
that instead and maintainers will work out a safe way to test.

- Le dépôt et le composant touchés, et la version ou le commit testé.
- Une description du problème et de son impact, en langage simple.
- Les étapes pour le reproduire, idéalement minimales, avec des données
  synthétiques seulement.
- Si vous croyez que le problème est déjà exploité, et pourquoi.
- Comment vous souhaitez être crédité, ou une mention claire que vous
  préférez ne pas être nommé.

N'incluez pas de vraies données personnelles, de vrais identifiants ni de
données de production dans un signalement. Si la reproduction semble les
exiger, décrivez-le plutôt et les personnes responsables trouveront une
façon sûre de tester.

## What to expect / À quoi s'attendre

MapleSpike is a small, volunteer-run effort. Security reports are taken
seriously and handled on a best-effort basis. There is no promised
response time, fix time, or service-level agreement, and this policy will
not pretend otherwise.

What maintainers will try to do, without guaranteeing a schedule:

- Acknowledge the report once a maintainer has read it.
- Confirm whether the issue reproduces, and assess impact honestly.
- Develop and test a fix or mitigation, then publish it with a note that
  describes the issue at a level that helps users without handing out a
  weaponised exploit.
- Credit the reporter as requested, once disclosure is safe.

If you have not heard back and believe the issue is being actively
exploited, a brief follow-up email with that subject line is welcome.

MapleSpike est un petit effort bénévole. Les signalements de sécurité sont
pris au sérieux et traités au mieux des efforts. Aucun délai de réponse ou
de correctif et aucune entente de niveau de service ne sont promis, et
cette politique ne prétendra pas le contraire.

Ce que les personnes responsables essaieront de faire, sans garantir
d'échéancier : accuser réception après lecture, confirmer si le problème se
reproduit et évaluer honnêtement l'impact, préparer et tester un correctif
ou une atténuation, le publier avec une note utile aux utilisatrices et
utilisateurs sans fournir d'exploit prêt à l'emploi, et créditer la
personne qui a signalé comme elle l'a demandé, lorsque la divulgation est
sûre.

## Supported versions / Versions soutenues

Support is per repository and follows the status label in that
repository's README:

- **Design and prototype** projects have no supported versions. Reports
  are still welcome and will inform the design, but there may be no fix
  release because there is no release.
- **Beta** projects support the latest published version only.
- **Stable** projects state their supported versions in their own
  `SECURITY.md`, which overrides this default.

Le soutien est par dépôt et suit l'étiquette d'état dans le README de ce
dépôt : les projets en conception ou en prototype n'ont pas de versions
soutenues, les projets en bêta soutiennent seulement la dernière version
publiée, et les projets stables indiquent leurs versions soutenues dans
leur propre `SECURITY.md`, qui remplace cette valeur par défaut.

## Good-faith research / Recherche de bonne foi

Good-faith security research on MapleSpike software is welcome: test
against your own installations and synthetic data, avoid degrading service
for others, do not access or retain other people's data, and report
promptly. This paragraph is a statement of intent from the project, not a
legal guarantee and not legal advice. It does not authorise testing
against systems you do not own or have permission to test.

La recherche de sécurité de bonne foi sur les logiciels MapleSpike est
bienvenue : testez sur vos propres installations avec des données
synthétiques, évitez de dégrader le service pour les autres, n'accédez pas
aux données d'autrui et ne les conservez pas, et signalez promptement. Ce
paragraphe est une déclaration d'intention du projet, pas une garantie
juridique ni un avis juridique. Il n'autorise pas les tests sur des
systèmes qui ne vous appartiennent pas ou que vous n'avez pas la
permission de tester.

## Encryption / Chiffrement

No PGP key is published for security@maplespike.ca at this time, and this
policy will not invent one. If your report is sensitive enough that plain
email is a problem, say so in a first short message without details, and
maintainers will agree on a safer channel with you.

Aucune clé PGP n'est publiée pour security@maplespike.ca pour le moment,
et cette politique n'en inventera pas une. Si votre signalement est assez
sensible pour que le courriel ordinaire pose problème, dites-le dans un
premier court message sans détails, et les personnes responsables
conviendront d'un canal plus sûr avec vous.
