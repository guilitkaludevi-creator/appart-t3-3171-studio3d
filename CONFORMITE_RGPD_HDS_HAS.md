# Conformité RGPD, HDS v2 & Qualification HAS (LAP/LAD) — `appart-t3-3171-studio3d`

> Document généré le **27 décembre 2026** pour le dépôt **`guilitkaludevi-creator/appart-t3-3171-studio3d`** (Studio Déco 3D — Appartement T3-3171).

---

## Synthèse rapide

| Volet | Statut |
|---|---|
| **HDS v2 (post-16 mai 2026)** | **NON soumis à HDS v2**. |
| **Qualification HAS (LAP / LAD / DM)** | **NI LAP, NI LAD, NI DM**. |
| **DPIA / AIPD (Art. 35 RGPD)** | **Exemption totale d'AIPD**. |
| **DPO (Art. 37 RGPD)** | **Non requis**. |
| **Hébergement recommandé** | **GitHub Pages (100 % gratuit, modifiable par `git push`)**. |

---

## 1. Fiche Registre des activités de traitement (Art. 30 RGPD)

- **Responsable de traitement** : Direction de l'établissement / Éditeur du projet *(à compléter : raison sociale, adresse, contact)*
- **Finalité** : Visualisation 3D WebGL d'aménagement intérieur d'un appartement.
- **Base légale** : Aucune collecte serveur de données personnelles.
- **Personnes concernées** : Utilisateur local.
- **Catégories de données** : Modèles 3D GLB et état local du navigateur uniquement.
- **Destinataires & sous-traitants** : GitHub Pages (statique uniquement).
- **Transferts hors UE/EEE** : Aucun transfert autorisé pour des données de santé en production réelle (stockage exclusif UE/EEE sous contrat HDS v2).
- **Durée de conservation** : Aucune donnée stockée côté serveur.
- **Mesures de sécurité techniques** : HTTPS/TLS, `Content-Security-Policy`, `HSTS`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, validation stricte des schémas, `default deny`, journalisation structurée et résilience réseau.

---

### 2. Attestation motivée d'exemption d'AIPD (Art. 35 RGPD)

- **Critères CNIL vérifiés** : aucune donnée de santé (Art. 9), aucun traitement à grande échelle présentant un risque élevé pour les droits et libertés, aucun profilage/décision automatisée.
- **Conclusion** : **Exemption d'AIPD confirmée**.

---

## 3. Délégué à la Protection des Données — DPO (Art. 37 RGPD)

- **Statut** : **Non requis**.
- **Contact DPO à renseigner avant mise en prod** : `dpo@<votre-etablissement>.fr`
- **Procédure officielle** : désignation en ligne sur [declarations.cnil.fr](https://www.cnil.fr/fr/designer-un-dpo) (pour les ESMS, un DPO mutualisé de fondation/groupe ou externe est accepté).

---

## 4. Hébergement certifié HDS v2 (fin des certificats v1 le 16 mai 2026)

> **Rappel ANS (`esante.gouv.fr`)** : Depuis le **16 mai 2026**, les certificats **HDS v1 ne sont plus valides**. Tout hébergeur traitant des données de santé à caractère personnel (DSCP) doit détenir un certificat **HDS v2.0 / v2.1** basé sur **ISO/IEC 27001:2022** et conforme au **décret SREN** (stockage exclusif UE/EEE).

**Point clé de transparence (coût)** :
- Aucun hébergeur certifié HDS v2 ne propose de **contrat HDS v2 gratuit** (GitHub Pages et Firebase Spark ne sont **pas** couverts par un contrat HDS v2).
- **Tant que le dépôt ne contient aucune vraie DSCP** (démos/données anonymisées), **GitHub Pages (100 % gratuit)** est parfaitement légal et reste modifiable à tout moment par `git push`.

| Hébergeur | Version cible | Activités couvertes | Déploiement depuis GitHub | Remarques |
|---|---|---|---|---|
| **Clever Cloud** *(FR)* | HDS v2 | **1 à 6** (PaaS complet) | **`git push` direct** | Le plus simple pour modifier et redéployer en continu |
| **Scaleway** *(FR/UE)* | HDS v2 | **1 à 4** (IaaS / conteneurs) | CI/CD Docker / Registry | Très économique en infra européenne |
| **OVHcloud** *(FR)* | HDS v2 | **1 à 6** | CI/CD Docker / Kubernetes | Offre souveraine SecNumCloud disponible |
| **3DS Outscale** *(FR)* | HDS v2 + SecNumCloud | **1 à 6** | CI/CD Docker | Référence marchés publics & hôpitaux |

**Vérification obligatoire avant contractualisation** : contrôler le certificat actif (numéro, validité, version v2.0/v2.1 et activités 1 à 6) sur le [registre officiel ANS — esante.gouv.fr](https://esante.gouv.fr/services/certification-des-hebergeurs-de-donnees-de-sante).

---

## 5. Qualification HAS — LAP / LAD / Dispositif Médical

- **Verdict** : **NI LAP, NI LAD, NI DM**.
- **Garde-fous d'évolution** : Ne pas intégrer de photos de personnes tierces sans consentement.

---

## 6. Exercice des droits RGPD (Art. 13–22)

Les personnes concernées peuvent exercer leurs droits d'accès, de rectification, d'effacement, de limitation et d'opposition auprès du responsable de traitement / DPO de l'établissement, et introduire une réclamation auprès de la **CNIL** ([cnil.fr](https://www.cnil.fr)).
