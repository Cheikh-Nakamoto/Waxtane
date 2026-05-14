# 🇸🇳 WaxtaneSys — Système d'Échange National pour la Santé Numérique

> **Vision** : Une interopérabilité souveraine, sécurisée et pérenne entre tous les acteurs de santé au Sénégal — publics, privés et communautaires — sans remplacer leurs systèmes existants.

---

## 📋 Table des matières

1. [Contexte & Problématique](#contexte--problématique)
2. [Architecture globale](#architecture-globale)
3. [Piliers technologiques](#piliers-technologiques)
4. [Gouvernance & Identité](#gouvernance--identité)
5. [Consentement & Traçabilité](#consentement--traçabilité)
6. [Feuille de route](#feuille-de-route)
7. [Prérequis & Déploiement](#prérequis--déploiement)
8. [Sécurité & Confidentialité](#sécurité--confidentialité)
9. [Migration vers datacenters locaux](#migration-vers-datacenters-locaux)
10. [Contribution](#contribution)
11. [Licence](#licence)

---

## Contexte & Problématique

Le Sénégal compte **plus de 50 initiatives eSanté/mSanté** développées par des partenaires techniques différents. Chacune possède sa propre base de données, ses serveurs et ses formats, créant un **"silo effect"** qui empêche la continuité des soins.

### Lacunes identifiées

| Lacune | Impact |
|--------|--------|
| **Fragmentation verticale** | DHIS2, iSanté, SEN CSU, mInfoSanté, LIS ne communiquent pas |
| **Absence d'identifiant patient unique** | Un patient = 5 dossiers dans 5 structures |
| **Gouvernance sans dents** | Aucun pouvoir de veto sur les nouveaux projets non conformes |
| **Données privées absentes** | Le secteur privé n'est pas intégré dans le système national |
| **Cadre juridique vide** | Pas de loi spécifique sur la santé numérique et la protection des données |
| **Connectivité rurale** | 150ème mondial pour l'accessibilité économique aux TIC |

### Vision de WaxtaneSys

Au lieu de remplacer les systèmes existants, SEN-HSN ajoute une **couche d'interopérabilité de gouvernance** qui les fait parler ensemble — aujourd'hui via IPFS et des nœuds distribués, demain via des **datacenters nationaux et régionaux**.

---

## Architecture globale

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    SYSTÈMES EXISTANTS (inchangés)                        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐         │
│  │  DHIS2  │ │ iSanté  │ │ SEN CSU │ │   LIS   │ │  PACS   │  ...    │
│  │(public) │ │(hôpital)│ │(assur.) │ │ (labo)  │ │(imagerie│          │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘         │
│       │            │            │            │            │              │
│  ┌────┴────┐  ┌────┴────┐  ┌────┴────┐  ┌────┴────┐  ┌────┴────┐       │
│  │ Adapter │  │ Adapter │  │ Adapter │  │ Adapter │  │ Adapter │       │
│  │  FHIR   │  │  FHIR   │  │  FHIR   │  │  FHIR   │  │  FHIR   │       │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘       │
├───────┼────────────┼────────────┼────────────┼────────────┼───────────┤
│       │            │            │            │            │            │
│  ┌────┴────────────┴────────────┴────────────┴────────────┴────┐       │
│  │              BUS DE SANTÉ NATIONAL (FHIR R4)                │       │
│  │   • Routage des requêtes                                   │       │
│  │   • Transformation sémantique (SNOMED CT, LOINC)           │       │
│  │   • Résolution d'identité (Master Patient Index)           │       │
│  │   • Cache temporaire                                       │       │
│  └──────────────────────────────┬─────────────────────────────┘       │
├─────────────────────────────────┼─────────────────────────────────────┤
│                                 │                                      │
│  ┌──────────────────────────────┴──────────────────────────────┐       │
│  │         HYPERLEDGER FABRIC — Couche de Confiance            │       │
│  │                                                             │       │
│  │  ┌─────────────────┐  ┌─────────────────┐                   │       │
│  │  │ Registre de     │  │ Smart Contracts │                   │       │
│  │  │ Consentement    │  │ (règles d'accès)│                   │       │
│  │  │ Patient (RCP)   │  │                 │                   │       │
│  │  └─────────────────┘  └─────────────────┘                   │       │
│  │                                                             │       │
│  │  ┌─────────────────┐  ┌─────────────────┐                   │       │
│  │  │ Audit Trail des │  │ Identités       │                   │       │
│  │  │ Échanges        │  │ Certifiées      │                   │       │
│  │  │ (qui-a-vu-quoi) │  │ (MSP national)  │                   │       │
│  │  └─────────────────┘  └─────────────────┘                   │       │
│  └─────────────────────────────────────────────────────────────┘       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │         IPFS / DATACENTERS LOCAUX — Couche de Stockage            │ │
│  │                                                                     │ │
│  │  • Données structurées FHIR (JSON/XML)                              │ │
│  │  • Données volumineuses (DICOM, PDF, vidéos)                        │ │
│  │  • Adressage par contenu (CID) — intégrité garantie                │ │
│  │  • Réplication multi-site (Dakar, Saint-Louis, Ziguinchor...)       │ │
│  │  • Chiffrement AES-256 avant stockage                               │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Piliers technologiques

### 1. FHIR R4 — Le langage commun

**Fast Healthcare Interoperability Resources (FHIR)** est le standard unique obligatoire pour tout échange.

- **Profils nationaux** : profils FHIR adaptés au contexte sénégalais (pathologies tropicales, vaccinologie, paludisme)
- **Terminologies** : mapping vers SNOMED CT, LOINC, et un catalogue local de terminologies
- **Ressources clés** : `Patient`, `Encounter`, `Observation`, `DocumentReference`, `Consent`, `AuditEvent`

> *Référence* : Africa CDC — "Africa on FHIR" initiative

### 2. Hyperledger Fabric — Le notaire distribué

Fabric ne stocke **pas** de données cliniques. Il stocke :

| Élément | Rôle |
|---------|------|
| **Consentements** | Smart contract `ConsentRegistry` — création, révocation, expiration |
| **Audit trail** | `AuditEvent` on-chain — qui a accédé à quelle ressource, quand, depuis où |
| **Identités** | Membership Service Provider (MSP) national — certificats x.509 par organisation |
| **Hashes** | Empreintes SHA-256 des ressources FHIR pour preuve d'intégrité |
| **Gouvernance** | Smart contract `AccessPolicy` — règles de partage public/privé, urgence médicale |

**Organisations du réseau (MSP)** :
- `msp-msas` — Ministère de la Santé
- `msp-adie` — Agence de l'Informatique de l'État
- `msp-chu-dantec` — CHU Le Dantec
- `msp-chu-fann` — CHU de Fann
- `msp-sencsu` — Agence Nationale CSU
- `msp-prive-assoc` — Association des cliniques privées (canal séparé)

### 3. IPFS — Stockage distribué & souverain

**InterPlanetary File System** est le protocole de stockage de contenu.

**Pourquoi IPFS maintenant ?**
- Démarrage immédiat sans attendre la construction d'un datacenter national
- Pas de point de défaillance unique
- Bande passante optimisée par géolocalisation des nœuds
- Fonctionnement hors ligne possible (cache local)

**Migration future** :
- Phase 1 : Nœuds IPFS sur serveurs existants (CHU, régions sanitaires)
- Phase 2 : Datacenter national à Diamniadio — nœuds IPFS maîtres
- Phase 3 : Datacenters régionaux (Saint-Louis, Ziguinchor, Thiès, Tambacounda)

**Sécurité** :
- Chiffrement **AES-256** des fichiers avant ajout à IPFS
- La clé de déchiffrement est distribuée via Fabric (smart contract `KeyEscrow`)
- Même avec le CID, un acteur non autorisé ne peut pas lire le contenu

### 4. Master Patient Index (MPI)

Résolveur d'identité national qui lie :
- **NIN** (Numéro d'Identification Nationale) — identité civique
- **ISU** (Identifiant Santé Unique) — identifiant médical
- **Biométrie** (empreinte digitale + iris pour les nourrissons)

Algorithme de **matching probabilistique** pour détecter les doublons (homonymes, fautes de saisie).

---

## Gouvernance & Identité

### Modèle de gouvernance multi-acteurs

```
┌─────────────────────────────────────┐
│   CONSEIL NATIONAL SANTÉ NUMÉRIQUE  │
│   (Présidence + MSAS + ADIE +      │
│    Ordre des Médecins + Mutuelles)  │
└──────────────┬──────────────────────┘
             │
    ┌────────┴────────┐
    │                 │
┌───┴───┐       ┌─────┴─────┐
│CSSDOS │       │ Comité    │
│(opér.)│       │ Technique │
│       │       │ Fabric/IPFS│
└───┬───┘       └─────┬─────┘
    │                 │
    └────────┬────────┘
             │
    ┌────────┴────────┐
    │   CANAUX FHIR   │
    │  (public/privé) │
    └─────────────────┘
```

### Identités certifiées

Chaque acteur du système possède une identité cryptographique (certificat x.509) émise par l'**Autorité de Certification Nationale Santé** (sous l'ADIE).

| Rôle | Certificat | Accès |
|------|-----------|-------|
| Médecin | `ROLE_MEDECIN` | Données de ses patients + urgence |
| Infirmier | `ROLE_INFIRMIER` | Données limitées + saisie |
| Agent CSU | `ROLE_CSU` | Données administratives + facturation |
| Patient | `ROLE_PATIENT` | Son propre dossier + consentement |
| Chercheur | `ROLE_RECHERCHE` | Données agrégées/anonymisées |

---

## Consentement & Traçabilité

### Smart Contract `ConsentRegistry`

Le patient contrôle granulairement qui voit quoi, via :
- **Application mobile** SEN-HSN Patient
- **Agent communautaire** avec tablette (zones sans smartphone)
- **SMS/USSD** pour les consentements simples (opt-in/opt-out)

**Modèle de consentement** :
```json
{
  "patientId": "ISU-12345678",
  "grantor": "ISU-12345678",
  "grantee": "ORG-chu-dantec",
  "resourceType": "Observation",
  "resourceId": "obs-glycemie-2025-001",
  "purpose": "TREATMENT",
  "startDate": "2025-06-01T00:00:00Z",
  "endDate": "2025-06-03T00:00:00Z",
  "policy": "http://sante.gouv.sn/policies/urgence",
  "signature": "0x3f2a..."
}
```

### Break-the-glass (Urgence médicale)

En cas d'urgence vitale, un médecin peut déclencher un accès temporaire **"break-the-glass"** qui :
1. Ouvre l'accès immédiat au dossier complet
2. Logge l'événement dans Fabric avec justification
3. Notifie automatiquement le patient dans les 24h
4. Soumet le cas à audit a posteriori par le CSSDOS

### Traçabilité complète

Tout accès à une donnée génère un `AuditEvent` on-chain :
- `who` : identité certifiée du demandeur
- `what` : CID de la ressource + type FHIR
- `when` : timestamp immuable
- `where` : nœud IPFS + système source
- `why` : référence au consentement valide ou code d'urgence
- `outcome` : succès / refus / erreur

---

## Feuille de route

### Phase 0 : Fondation (Mois 0-6)
- [ ] Création du Conseil National Santé Numérique
- [ ] Émission des certificats racine (MSP national)
- [ ] Déploiement de 4 nœuds Fabric (MSAS, ADIE, CHU Le Dantec, CHU de Fann)
- [ ] Déploiement de 4 nœuds IPFS sur serveurs existants
- [ ] Formation des administrateurs système (20 personnes)

### Phase 1 : Pilote (Mois 6-18)
- [ ] Wrappers FHIR pour DHIS2 + iSanté + SEN CSU
- [ ] Master Patient Index pilote (région de Dakar)
- [ ] Application mobile de consentement patient (10 000 patients)
- [ ] Audit trail opérationnel pour tous les échanges pilotes
- [ ] Évaluation par le CSSDOS + ajustements

### Phase 2 : Extension régionale (Mois 18-36)
- [ ] Déploiement dans 4 régions sanitaires (Thiès, Saint-Louis, Ziguinchor, Kaolack)
- [ ] Intégration des laboratoires (LIS) et imagerie (PACS)
- [ ] Connexion volontaire des cliniques privées (canal séparé)
- [ ] Sync asynchrone pour les postes de santé communautaires
- [ ] Datacenter national de santé (Diamniadio) — construction lancée

### Phase 3 : Souveraineté (Mois 36-60)
- [ ] Migration des nœuds IPFS maîtres vers le datacenter national
- [ ] Datacenters régionaux opérationnels (géo-réplication)
- [ ] Loi cadre sur la santé numérique adoptée et appliquée
- [ ] Interopérabilité obligatoire pour tout nouveau financement santé numérique
- [ ] Académie Sénégalaise de Santé Numérique (formation continue)

---

## Prérequis & Déploiement

### Stack technique

| Composant | Technologie | Version |
|-----------|-------------|---------|
| Blockchain | Hyperledger Fabric | 2.5+ |
| API FHIR | HAPI FHIR / FHIR Works on AWS | R4 |
| Stockage | IPFS (Kubo) | 0.28+ |
| Bus | Apache Camel + FHIR | 4.x |
| Base de données | PostgreSQL + Citus (sharding) | 16+ |
| Cache | Redis Cluster | 7.x |
| Conteneurs | Kubernetes (K8s) | 1.29+ |
| Monitoring | Prometheus + Grafana | Dernière |

### Déploiement local (développement)

```bash
# 1. Cloner le repo
git clone https://github.com/sante-gouv-sn/sen-hsn.git
cd sen-hsn

# 2. Lancer le réseau Fabric de test
./scripts/fabric-up.sh

# 3. Lancer les nœuds IPFS locaux
./scripts/ipfs-up.sh

# 4. Démarrer le Bus FHIR + MPI
docker-compose -f docker-compose.dev.yml up

# 5. Exécuter les tests d'intégration
./scripts/test-integration.sh
```

### Déploiement production

Voir `/docs/deployment/production.md` pour :
- Configuration HA des nœuds Fabric (RAFT consensus)
- Cluster IPFS avec IPFS Cluster
- Kubernetes manifests pour le Bus FHIR
- Procédures de backup et disaster recovery

---

## Sécurité & Confidentialité

### Principes de sécurité

1. **Zero Trust** : aucun système n'est de confiance par défaut, même à l'intérieur du périmètre national
2. **Privacy by Design** : minimisation des données, pseudonymisation, chiffrement
3. **Défense en profondeur** : chiffrement au repos + en transit + au niveau application
4. **Souveraineté** : hébergement national, clés de chiffrement gérées par l'État

### Chiffrement

| Niveau | Méthode | Gestion |
|--------|---------|---------|
| Transport | TLS 1.3 | Let's Encrypt + certificats nationaux |
| Repos (IPFS) | AES-256-GCM | Clés dérivées via Fabric `KeyEscrow` |
| Blockchain | Certificats x.509 | MSP national (ADIE) |
| Application | OAuth 2.0 + SMART on FHIR | Identity Provider national |

### Conformité réglementaire (future)

SEN-HSN est conçu pour être conforme à la **loi cadre sur la santé numérique** en préparation au Sénégal, ainsi qu'aux standards :
- **GDPR** (principes)
- **HIPAA** (référence technique)
- **LOPSI** (Loi d'Orientation sur la Protection des Données à caractère Personnel au Sénégal)

---

## Migration vers datacenters locaux

### Phase actuelle : IPFS sur infrastructure existante

- Nœuds IPFS déployés sur les serveurs des CHU et directions régionales
- Réplication minimale : **3 copies** par fichier
- Aucun investissement en datacenter nécessaire

### Phase intermédiaire : Datacenter national (Diamniadio)

- Construction d'un **datacenter Tier III** dans la zone technologique de Diamniadio
- Migration des nœuds IPFS "maîtres" (pinning services, réplication froid)
- Les hôpitaux conservent des **nœuds de cache IPFS** locaux pour la latence
- Opérateurs : ADIE + MSAS en co-gestion

### Phase finale : Fédération régionale

| Datacenter | Région | Rôle |
|------------|--------|------|
| DKR-DC | Dakar / Diamniadio | Maître national + backup |
| SL-DC | Saint-Louis | Nord — données patients locaux |
| ZIG-DC | Ziguinchor | Sud — données patients locaux |
| THI-DC | Thiès | Centre-Ouest — données patients locaux |
| TAM-DC | Tambacounda | Est — données patients locaux |

**Géo-réplication intelligente** :
- Les données d'un patient du Sud sont stockées préférentiellement à Ziguinchor
- Backup automatique à Dakar
- Si une région est coupée du réseau national, elle continue de fonctionner localement (mode "partition tolérant")

### Avantages de cette approche progressive

| Critère | IPFS maintenant | Datacenter demain |
|---------|----------------|-------------------|
| Coût initial | Nul (serveurs existants) | Élevé mais différé |
| Souveraineté | Partielle (protocole ouvert) | Totale (infrastructure nationale) |
| Résilience | Haute (P2P) | Haute (redondance géo) |
| Latence | Variable | Optimisée (edge caching) |
| Migration | Transparente (CID identiques) | Transparente |

---

## Contribution

### Qui peut contribuer ?

- **Développeurs** : wrappers FHIR, smart contracts Fabric, applications mobiles
- **Cliniciens** : définition des profils FHIR nationaux, workflows médicaux
- **Administrateurs système** : déploiement, monitoring, sécurité
- **Chercheurs** : évaluation d'impact, modélisation épidémiologique
- **Citoyens** : retours d'expérience via l'application patient

### Processus de contribution

1. Fork du repository
2. Création d'une branche (`feature/xxx` ou `fix/xxx`)
3. Respect des standards de code (`/docs/CONTRIBUTING.md`)
4. Tests unitaires + tests d'intégration passants
5. Pull Request avec review par au moins 2 maintainers
6. Merge après validation du CSSDOS (pour les composants critiques)

### Canaux de communication

- **Discussions** : GitHub Discussions (architecture, questions)
- **Urgences sécurité** : security@sante.gouv.sn
- **Support technique** : support-hsn@adie.sn

---

## Licence

Ce projet est sous licence **Apache 2.0**.

> **Pourquoi Apache 2.0 ?** Cette licence permet au secteur privé sénégalais d'utiliser, modifier et intégrer SEN-HSN dans ses propres systèmes sans restriction, tout en préservant la traçabilité des contributions. Elle encourage l'adoption massive nécessaire à l'interopérabilité.

```
Copyright 2025 République du Sénégal — Ministère de la Santé et de l'Action Sociale

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

## 🙏 Remerciements

- **Africa CDC** — Initiative "Africa on FHIR"
- **HISP / University of Oslo** — DHIS2 et l'écosystème de santé numérique africaine
- **Hyperledger Foundation** — Frameworks blockchain open source
- **Protocol Labs** — IPFS et la vision du web décentralisé
- **Expertise France & AFD** — Appui au projet SIAMO et à la gouvernance des données
- **Transform Health Sénégal** — Plaidoyer pour la loi cadre santé numérique

---

> **"La santé numérique ne se construit pas en silo. Elle se tisse en réseau — souverain, sécurisé, et au service du patient."**
>
> *— Vision SEN-HSN, 2025*
